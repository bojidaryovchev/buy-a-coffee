---
name: Buy a Coffee
description: Bulgarian coffee shop for beans, capsules and pods, organised by the machine the customer owns.
colors:
  ink-900: "#23180f"
  ink-700: "#463b32"
  ink-500: "#5f544c"
  ink-300: "#726860"
  paper: "#faf6ee"
  paper-raised: "#ffffff"
  paper-sunken: "#f2ece1"
  well: "#ffffff"
  pine-900: "#002c1d"
  pine-700: "#0b4f38"
  pine-500: "#237356"
  pine-200: "#b7dbca"
  pine-100: "#d8f0e5"
  gold-600: "#ac7c26"
  gold-500: "#bc8a35"
  gold-300: "#e0b76c"
  gold-100: "#f9ebcf"
  clay-600: "#963912"
  clay-500: "#d67047"
  clay-100: "#fee5db"
  line: "#ded8cf"
  line-strong: "#8d8579"
  positive: "#17653c"
  caution: "#794d0b"
  caution-100: "#f9edc8"
  critical: "#b7191c"
  critical-100: "#fde7e4"
  sys-nespresso-original: "#7a2b56"
  sys-nespresso-original-100: "#fce3ee"
  sys-dolce-gusto: "#0e5a65"
  sys-dolce-gusto-100: "#d5f1f6"
  sys-a-modo-mio: "#543a8b"
  sys-a-modo-mio-100: "#ece8fe"
  sys-caffitaly: "#475b1d"
  sys-caffitaly-100: "#e4f1d1"
  sys-lavazza-blue: "#154d8c"
  sys-lavazza-blue-100: "#dfedfe"
  sys-ese-pod: "#444e5b"
  sys-ese-pod-100: "#e3e8f0"
  sys-beans: "#5d381e"
  sys-beans-100: "#f7e4d4"
  espresso-900: "#1a120c"
  espresso-200: "#d9c9b7"
  illo-crema: "#c7894a"
  illo-bean-300: "#9a6337"
  illo-bean-500: "#5a331a"
  illo-bean-700: "#2c170a"
  illo-stain: "#7a4a26"
typography:
  hero:
    fontFamily: "Literata, Georgia, 'Times New Roman', serif"
    fontSize: "64px"
    fontWeight: 600
    lineHeight: 1.04
    letterSpacing: "-0.015em"
  hero-sm:
    fontFamily: "Literata, Georgia, 'Times New Roman', serif"
    fontSize: "31px"
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: "-0.015em"
  hero-accent:
    fontFamily: "Literata, Georgia, 'Times New Roman', serif"
    fontStyle: "italic"
    fontSize: "64px"
    fontWeight: 500
    lineHeight: 1.04
    letterSpacing: "-0.015em"
  page-title:
    fontFamily: "Literata, Georgia, 'Times New Roman', serif"
    fontSize: "40px"
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: "-0.015em"
  page-title-sm:
    fontFamily: "Literata, Georgia, 'Times New Roman', serif"
    fontSize: "24px"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "-0.015em"
  section-title:
    fontFamily: "Literata, Georgia, 'Times New Roman', serif"
    fontSize: "31px"
    fontWeight: 600
    lineHeight: 1.19
    letterSpacing: "-0.015em"
  section-title-sm:
    fontFamily: "Literata, Georgia, 'Times New Roman', serif"
    fontSize: "24px"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "-0.015em"
  panel-title:
    fontFamily: "Literata, Georgia, 'Times New Roman', serif"
    fontSize: "20px"
    fontWeight: 600
    lineHeight: 1.4
  price-lg:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "31px"
    fontWeight: 600
    lineHeight: 1.19
    fontFeature: "tnum 1"
  price:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 600
    lineHeight: 1.53
    fontFeature: "tnum 1"
  body:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.54
  card-title:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 500
    lineHeight: 1.54
  control:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 500
    lineHeight: 1.6
  input:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  caption:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    lineHeight: 1.45
    letterSpacing: "0.06em"
rounded:
  xs: "2px"
  sm: "4px"
  md: "6px"
  lg: "10px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "40px"
  section: "64px"
  section-sm: "48px"
components:
  button-primary:
    backgroundColor: "{colors.pine-900}"
    textColor: "{colors.paper}"
    rounded: "{rounded.sm}"
    padding: "10px 20px"
  button-primary-hover:
    backgroundColor: "{colors.pine-700}"
  button-accent:
    backgroundColor: "{colors.gold-500}"
    textColor: "{colors.ink-900}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
  button-accent-hover:
    backgroundColor: "{colors.gold-600}"
  button-secondary:
    backgroundColor: "{colors.paper-raised}"
    textColor: "{colors.ink-900}"
    rounded: "{rounded.sm}"
    padding: "10px 20px"
  button-on-espresso:
    backgroundColor: "transparent"
    textColor: "{colors.paper}"
    borderColor: "{colors.espresso-200}"
    rounded: "{rounded.sm}"
    padding: "10px 20px"
  button-on-espresso-hover:
    borderColor: "{colors.gold-300}"
  card-product:
    backgroundColor: "transparent"
    rounded: "{rounded.md}"
    padding: "0"
  card-product-well:
    backgroundColor: "{colors.well}"
    gradientTo: "{colors.paper-sunken}"
    rounded: "{rounded.md}"
  input-text:
    backgroundColor: "{colors.paper-raised}"
    textColor: "{colors.ink-900}"
    rounded: "{rounded.sm}"
    padding: "0 12px"
    height: "48px"
  badge-reduction:
    backgroundColor: "{colors.clay-600}"
    textColor: "{colors.paper-raised}"
    rounded: "{rounded.xs}"
    padding: "2px 6px"
  announcement-bar:
    backgroundColor: "{colors.pine-900}"
    textColor: "{colors.paper}"
  band-espresso:
    backgroundColor: "{colors.espresso-900}"
    textColor: "{colors.paper}"
---

# Design System: Buy a Coffee

This document is the standard that components are reviewed against. Where it
names a Tailwind class, the class is the specification. Where a component in
the repository disagrees with it, the component is wrong.

Tokens live in `apps/web/src/app/globals.css`. Token names are an interface used
across the storefront and the admin panel: a name is never renamed or removed.

Where this document gives a link's target it names the page, and in brackets
the route in `apps/web/src/lib/routes.ts` (`routes.wizard`). No component
writes a path: every `href` is built by `href(locale, …)`, `categoryHref`,
`productHref` or `brandHref` from that file, so the address carries the locale
and the slug tables decide its spelling. File paths under `app/` are relative
to `apps/web/src/`.

## Overview

**North star: the counter of a well-stocked espresso bar, lit.** The shelf behind
the counter is loud — twenty brands, every pack a different colour. The counter
is dark green under warm light, the walls are cream, a cup steams at one end,
the price list is set in one typeface, and the person behind it asks one
question first: _what machine do you have?_

Three layers carry that, and they must agree:

1. **Navigation is machine first.** The catalog is entered by brewing system and
   by machine model, ahead of brand and ahead of product type.
2. **The interface is quiet; the packs carry the colour.** Warm neutrals, pine as
   the structural anchor, one gold accent, hairlines instead of shadows.
3. **The voice is a plain-spoken advisor.** See `PRODUCT.md`, "Voice".

**Key characteristics**

- Pine green, cream paper, one gold. Clay appears only where a price was reduced.
- Seven brewing-system colours, each one always beside the system's name, on
  our own small drawing of the system's capsule (see "System icon").
- A serif display face for headings, a sans face for everything a customer reads
  to decide: names, prices, facts.
- Squared geometry: radii of 2 to 10 px. No control or container is
  pill-shaped.
- Flat. Structure comes from tone, space and hairlines, used sparingly. Shadows
  are for things that float over the page, and for the pack that stands on it.
- Every figure a customer compares is tabular and carries its unit.
- Packshots are cut out and stand on their well with a soft contact shadow. A
  pack not yet cut out sits on pure white, as it was photographed (see
  "Imagery").
- One drawn motif, the curl from the mark, and a small set of our own drawings
  — beans, steam, a cup, crema, a cup ring, a spill. Never a photograph of
  them.
- Motion marks arrival, feedback and progress, and never costs a Web Vitals
  budget (see "Motion").

**What was wrong before, and what this fixes.** The first build had no imagery
on the home page and read closer to a law firm than a coffee shop; the logo was
gold and brown and shared no colour with a green-and-grey interface; and the
catalog was organised by product type when customers shop by the machine they
own. The identity — pine, cream, Literata over Inter, small radii — was coherent
and stays.

**What was still wrong in October, and what Phase K fixes.** A design review
after launch found the system sound and three things that read as cheap before
any styling does: packshots on their own light-grey photo grounds, which drew a
grey rectangle inside every white well and left packs at random scales; a
bordered box around nearly everything, so nothing stood out; and no material —
no light, texture or depth, nothing on the home page that said coffee except
the words. Phase K (`IMPLEMENTATION_PLAN.md`) cuts the packs out, takes most of
the boxes away, and adds the material of a cup of coffee — drawn, light and
fast.

## Colors

All values are OKLCH in `globals.css`. The hex in the front matter is the sRGB
value Chromium paints, to within one step per channel.

### Neutral — ink and paper

Warm, on the hue of the wordmark's brown lettering (`#291500`), so text and logo
read as one material.

| Token          | Value                   | Hex       | Role                                                                                       |
| -------------- | ----------------------- | --------- | ------------------------------------------------------------------------------------------ |
| `ink-900`      | `oklch(0.22 0.025 60)`  | `#23180f` | Body text, headings, prices, text on gold.                                                 |
| `ink-700`      | `oklch(0.36 0.022 60)`  | `#463b32` | Secondary text: descriptions, navigation links at rest, neutral badge text.                |
| `ink-500`      | `oklch(0.455 0.02 60)`  | `#5f544c` | Meta: brand line, captions, table labels, helper text.                                     |
| `ink-300`      | `oklch(0.525 0.018 60)` | `#726860` | The floor: counts, struck-through old price, placeholder text, separators, quiet icons.    |
| `paper`        | `oklch(0.975 0.012 85)` | `#faf6ee` | The page.                                                                                  |
| `paper-raised` | `oklch(1 0 0)`          | `#ffffff` | Cards, panels, inputs, dropdowns, the drawer.                                              |
| `paper-sunken` | `oklch(0.945 0.016 85)` | `#f2ece1` | Bands, the footer, neutral badges, hover fill, skeletons, the image placeholder.           |
| `well`         | `oklch(1 0 0)`          | `#ffffff` | The ground of a packshot well. Equal to `paper-raised` today; a separate name on purpose.  |
| `line`         | `oklch(0.885 0.014 80)` | `#ded8cf` | Dividers and the edges of cards and panels. Decorative: carries no meaning by itself.      |
| `line-strong`  | `oklch(0.62 0.02 75)`   | `#8d8579` | The edge of a control: inputs, selects, checkboxes, secondary buttons, chips. 3:1 or more. |

### Primary — pine

The anchor. Structure, primary actions, links and focus.

| Token      | Value                   | Hex       | Role                                                                                       |
| ---------- | ----------------------- | --------- | ------------------------------------------------------------------------------------------ |
| `pine-900` | `oklch(0.26 0.055 165)` | `#002c1d` | Announcement bar, hero band, primary button, selected chip and page.                       |
| `pine-700` | `oklch(0.38 0.075 165)` | `#0b4f38` | Link text, price per cup, the focus ring, primary-button hover, filled intensity segments. |
| `pine-500` | `oklch(0.5 0.09 165)`   | `#237356` | Hover and selected borders. Not a fill.                                                    |
| `pine-200` | `oklch(0.86 0.045 165)` | `#b7dbca` | Secondary text and ghost-button border on `pine-900`. Never on paper.                      |
| `pine-100` | `oklch(0.935 0.03 165)` | `#d8f0e5` | Wash: positive badge, selected option, success panel, text selection.                      |

### Accent — gold

Sampled from the mark: the modal pixel of `apps/web/public/logo-icon-only.png`
is `#bb8936`; `gold-500` paints `#bc8a35`.

| Token      | Value                     | Hex       | Role                                                                                     |
| ---------- | ------------------------- | --------- | ---------------------------------------------------------------------------------------- |
| `gold-500` | `oklch(0.667 0.117 77.5)` | `#bc8a35` | Fill under `ink-900`: the accent button, the step numeral. A rule or icon on `pine-900`. |
| `gold-600` | `oklch(0.62 0.115 78)`    | `#ac7c26` | Hover of the accent button on a light ground.                                            |
| `gold-300` | `oklch(0.8 0.105 82)`     | `#e0b76c` | Text, links and the focus ring on `pine-900`; hover of the accent button on `pine-900`.  |
| `gold-100` | `oklch(0.945 0.04 85)`    | `#f9ebcf` | Wash for one advisory panel per page (the wizard entry).                                 |

### Reduction — clay

| Token      | Value                  | Hex       | Role                                                                     |
| ---------- | ---------------------- | --------- | ------------------------------------------------------------------------ |
| `clay-600` | `oklch(0.47 0.135 40)` | `#963912` | The reduced price, the reduction badge fill, the "Промоции" link.        |
| `clay-500` | `oklch(0.655 0.14 42)` | `#d67047` | A 1 px rule or border on `paper` or `paper-raised` around reduced goods. |
| `clay-100` | `oklch(0.94 0.03 45)`  | `#fee5db` | Wash behind the promotions band.                                         |

### Second ground — espresso

Darker and warmer than pine, on the hue of the ink. It exists so that a page
does not open and close on the same green: pine for the hero, espresso for the
last dark band.

| Token          | Value                  | Hex       | Role                                                                                     |
| -------------- | ---------------------- | --------- | ---------------------------------------------------------------------------------------- |
| `espresso-900` | `oklch(0.19 0.018 58)` | `#1a120c` | The Vending Zone band and the machine-finder tile. Nothing else.                         |
| `espresso-200` | `oklch(0.845 0.03 72)` | `#d9c9b7` | Secondary text and ghost-button border on `espresso-900`. The `pine-200` of that ground. |

An element on it carries `.on-espresso`, which turns the focus ring to
`gold-300`, as `.on-pine` does.

### Status

| Token          | Value                   | Hex       | Role                                                         |
| -------------- | ----------------------- | --------- | ------------------------------------------------------------ |
| `positive`     | `oklch(0.45 0.1 155)`   | `#17653c` | Positive text where `pine-900` on `pine-100` is not used.    |
| `caution`      | `oklch(0.46 0.095 70)`  | `#794d0b` | Caution text: "По поръчка", a caveat, the title of a notice. |
| `caution-100`  | `oklch(0.945 0.05 92)`  | `#f9edc8` | Wash for a caution badge or notice.                          |
| `critical`     | `oklch(0.5 0.19 27)`    | `#b7191c` | Form errors, invalid borders, the danger button. Forms only. |
| `critical-100` | `oklch(0.945 0.025 25)` | `#fde7e4` | Wash for an error summary.                                   |

### Brewing systems

One hue per system, keyed by `BrewingSystemId` in
`apps/web/src/lib/recommend/systems.ts`. Each has a solid and a wash.

| System id            | Shown as           | Solid `sys-<id>`        | Hex       | Wash `sys-<id>-100`     | Hex       |
| -------------------- | ------------------ | ----------------------- | --------- | ----------------------- | --------- |
| `nespresso-original` | Nespresso Original | `oklch(0.42 0.12 350)`  | `#7a2b56` | `oklch(0.94 0.03 350)`  | `#fce3ee` |
| `dolce-gusto`        | Dolce Gusto        | `oklch(0.43 0.07 210)`  | `#0e5a65` | `oklch(0.94 0.03 210)`  | `#d5f1f6` |
| `a-modo-mio`         | Lavazza A Modo Mio | `oklch(0.42 0.13 295)`  | `#543a8b` | `oklch(0.94 0.03 295)`  | `#ece8fe` |
| `caffitaly`          | Caffitaly          | `oklch(0.44 0.09 125)`  | `#475b1d` | `oklch(0.94 0.045 125)` | `#e4f1d1` |
| `lavazza-blue`       | Lavazza Blue       | `oklch(0.42 0.12 255)`  | `#154d8c` | `oklch(0.94 0.027 255)` | `#dfedfe` |
| `ese-pod`            | Дози ESE           | `oklch(0.42 0.025 255)` | `#444e5b` | `oklch(0.93 0.012 255)` | `#e3e8f0` |
| `beans`              | Кафе на зърна      | `oklch(0.38 0.065 55)`  | `#5d381e` | `oklch(0.93 0.03 65)`   | `#f7e4d4` |

The hues are chosen to be distinct from each other and from pine (165), gold
(78), clay (40) and critical (27). They are not the system owners' brand
colours and are not meant to be.

**Using them.** A system id arrives at runtime, and Tailwind cannot generate a
class assembled from one. Put `data-system={system.id}` on the element instead.
`globals.css` then sets two custom properties on it and its children:

- `--system` — the solid. Use as `text-(--system)`, `bg-(--system)`,
  `border-(--system)`.
- `--system-wash` — the wash. Use as `bg-(--system-wash)`.

An unknown id resolves to `ink-700` on `paper-sunken`, so a system added before
it has a colour still renders legibly.

Sanctioned uses of a system colour, and no others:

| Use                                    | Foreground     | Background      | Lowest measured ratio |
| -------------------------------------- | -------------- | --------------- | --------------------- |
| System badge                           | `--system`     | `--system-wash` | 6.39 (Caffitaly)      |
| System icon (a graphic: 3:1 needed)    | `--system`     | wash or paper   | 6.39 (Caffitaly)      |
| System name as text on a page or card  | `--system`     | any paper tone  | 6.41 (Caffitaly)      |
| Solid tile edge or swatch + white text | `paper-raised` | `--system`      | 7.54 (Caffitaly)      |
| Body text on a system tile             | `ink-900`      | `--system-wash` | 14.06 (beans)         |

### Drawing tones

The colours of our own drawings (see "Imagery") and nothing else.

| Token           | Value                   | Hex       | Role                                     |
| --------------- | ----------------------- | --------- | ---------------------------------------- |
| `illo-crema`    | `oklch(0.68 0.11 64)`   | `#c7894a` | Crema, the surface of a cup, warm light. |
| `illo-bean-300` | `oklch(0.55 0.093 57)`  | `#9a6337` | A bean's highlight.                      |
| `illo-bean-500` | `oklch(0.365 0.068 52)` | `#5a331a` | A bean's body; coffee in a cup.          |
| `illo-bean-700` | `oklch(0.23 0.04 51)`   | `#2c170a` | A bean's crease, a dark roast, a spill.  |
| `illo-stain`    | `oklch(0.457 0.082 56)` | `#7a4a26` | A cup ring on paper, at 4 to 30 % alpha. |

**The Drawing Tone Rule.** A drawing tone is never text, never a control, never
a border and never a meaning. It has no rows in the contrast table for the same
reason the brand logos have none: nothing is read from it.

### Named rules

**The One Gold Rule.** Gold is a fill under `ink-900`, used for the single most
important action in a viewport. At most one `gold-500` control is visible at a
time. Gold is never text on a paper tone: `gold-500` on `paper` measures 2.85:1.
On `pine-900` it may be text, as `gold-300` (8.09:1). On `espresso-900` it may
be text as itself (`gold-500`, 6.00:1) or as `gold-300` (9.82:1).

**The Gold Ground Rule.** The accent button sits on `pine-900` (edge 4.95:1),
on `espresso-900` (edge 6.00:1) or on `paper-raised` (edge 3.07:1). It never
sits directly on `paper` or `paper-sunken`, where its edge falls under 3:1.

**The Clay Means Reduced Rule.** Clay marks a price that went down: the reduced
price, the reduction badge, the promotions link and band, and the cart's
"Спестявате" line. It is not a caution
colour, a brand flourish or a hover state. Cautions use `caution`.

**The Critical Stays In Forms Rule.** `critical` appears on a form error and a
destructive admin action. "Изчерпан" is not an error and is a neutral badge.
This keeps red and clay from ever sitting side by side on a product.

**The Named Colour Rule.** A system colour never appears without the system's
name in text beside it. A system icon alone, a coloured border alone, a legend
somewhere else on the page: none of these is enough.

**The Cut-out Rule.** A pack that has an approved cut-out stands on its well
with a contact shadow; a pack that has none sits on `well` exactly as it was
photographed, because any tinted ground draws a rectangle around a photograph.
See "Imagery". This replaces the White Well Rule, which held while no pack was
cut out.

**The Measured Contrast Rule.** A text and background pairing is allowed only if
it is in the table below. Adding one means measuring it and adding the row.
Opacity is not used to lighten text; use the next ink step.

### Measured contrast

Method: each OKLCH value is converted to linear sRGB, clipped to gamut (no token
is out of gamut), encoded to 8-bit sRGB, and the WCAG 2.x relative-luminance
contrast ratio is computed from the 8-bit values. Ratios are truncated to two
decimals, never rounded up. The 8-bit values were checked against what Chromium
paints for every token (41 of 41 within one step per channel). `a/NN/b` means
`a` at NN% alpha composited over `b`.

Required: 4.5 for text, 3 for the edge of a control or a graphic that carries
meaning. Rows marked PROHIBITED and LEGACY fail on purpose and are listed so
that nobody measures them again; see "Migration" at the end.

| Foreground               | Background                   | Ratio | Required | Result | Use                                                                                        |
| ------------------------ | ---------------------------- | ----- | -------- | ------ | ------------------------------------------------------------------------------------------ |
| `ink-900`                | `paper`                      | 16.11 | 4.5      | pass   | body text, headings                                                                        |
| `ink-900`                | `paper-raised`               | 17.36 | 4.5      | pass   | text on cards, inputs                                                                      |
| `ink-900`                | `paper-sunken`               | 14.77 | 4.5      | pass   | text in wells, footer                                                                      |
| `ink-700`                | `paper`                      | 10.08 | 4.5      | pass   | secondary text                                                                             |
| `ink-700`                | `paper-raised`               | 10.86 | 4.5      | pass   | secondary text on cards                                                                    |
| `ink-700`                | `paper-sunken`               | 9.24  | 4.5      | pass   | neutral badge, notices                                                                     |
| `ink-500`                | `paper`                      | 6.81  | 4.5      | pass   | meta, captions                                                                             |
| `ink-500`                | `paper-raised`               | 7.34  | 4.5      | pass   | meta on cards                                                                              |
| `ink-500`                | `paper-sunken`               | 6.24  | 4.5      | pass   | meta in wells, footer                                                                      |
| `ink-300`                | `paper`                      | 5.04  | 4.5      | pass   | counts, struck-through old price, placeholder                                              |
| `ink-300`                | `paper-raised`               | 5.43  | 4.5      | pass   | same, on cards and inputs                                                                  |
| `ink-300`                | `paper-sunken`               | 4.62  | 4.5      | pass   | same, in wells                                                                             |
| `paper`                  | `pine-900`                   | 14.13 | 4.5      | pass   | primary button, utility strip, footer band                                                 |
| `paper-raised`           | `pine-900`                   | 15.23 | 4.5      | pass   | text on pine                                                                               |
| `paper`                  | `pine-700`                   | 8.89  | 4.5      | pass   | primary button hover                                                                       |
| `pine-200`               | `pine-900`                   | 10.15 | 4.5      | pass   | secondary text on pine                                                                     |
| `gold-300`               | `pine-900`                   | 8.09  | 4.5      | pass   | eyebrow, links and focus ring on pine                                                      |
| `gold-500`               | `pine-900`                   | 4.95  | 3        | pass   | gold rule or icon on pine (non-text)                                                       |
| `pine-900`               | `paper`                      | 14.13 | 4.5      | pass   | emphasised text                                                                            |
| `pine-900`               | `pine-100`                   | 12.71 | 4.5      | pass   | positive badge, selected option                                                            |
| `pine-700`               | `paper`                      | 8.89  | 4.5      | pass   | links, price per cup, focus ring                                                           |
| `pine-700`               | `paper-raised`               | 9.59  | 4.5      | pass   | links on cards, focus ring                                                                 |
| `pine-700`               | `paper-sunken`               | 8.15  | 4.5      | pass   | links in wells, focus ring                                                                 |
| `pine-700`               | `pine-100`                   | 7.99  | 4.5      | pass   | link on hover wash                                                                         |
| `pine-500`               | `paper`                      | 5.32  | 3        | pass   | hover and selected border (non-text)                                                       |
| `pine-500`               | `paper-raised`               | 5.74  | 3        | pass   | selected border on cards (non-text)                                                        |
| `pine-500`               | `paper`                      | 5.32  | 4.5      | pass   | text (one existing use)                                                                    |
| `ink-900`                | `gold-500`                   | 5.64  | 4.5      | pass   | accent button, announcement bar, step numeral                                              |
| `ink-900`                | `gold-600`                   | 4.68  | 4.5      | pass   | accent button hover                                                                        |
| `pine-900`               | `gold-500`                   | 4.95  | 4.5      | pass   | pine text on accent fill                                                                   |
| `ink-900`                | `gold-300`                   | 9.23  | 4.5      | pass   | accent button hover on pine                                                                |
| `ink-900`                | `gold-100`                   | 14.73 | 4.5      | pass   | text on gold wash                                                                          |
| `ink-700`                | `gold-100`                   | 9.21  | 4.5      | pass   | secondary text on gold wash                                                                |
| `gold-500`               | `paper`                      | 2.85  | 4.5      | FAIL   | PROHIBITED: gold text on cream                                                             |
| `gold-600`               | `paper`                      | 3.43  | 3        | pass   | gold graphic on paper (non-text)                                                           |
| `paper-raised`           | `clay-600`                   | 7.26  | 4.5      | pass   | reduction badge                                                                            |
| `paper`                  | `clay-600`                   | 6.73  | 4.5      | pass   | reduction badge                                                                            |
| `paper`                  | `clay-500`                   | 3.10  | 4.5      | FAIL   | LEGACY: Badge accent (failed before this change too); use clay-600                         |
| `clay-600`               | `paper`                      | 6.73  | 4.5      | pass   | reduction text                                                                             |
| `clay-600`               | `paper-raised`               | 7.26  | 4.5      | pass   | reduction text on cards                                                                    |
| `clay-600`               | `paper-sunken`               | 6.17  | 4.5      | pass   | reduction text in wells                                                                    |
| `clay-600`               | `clay-100`                   | 6.03  | 4.5      | pass   | reduction text on wash                                                                     |
| `clay-600`               | `clay-100/60/paper`          | 6.31  | 4.5      | pass   | existing promotions band                                                                   |
| `ink-900`                | `clay-100`                   | 14.42 | 4.5      | pass   | text on reduction wash                                                                     |
| `ink-700`                | `clay-100`                   | 9.02  | 4.5      | pass   | secondary text on reduction wash                                                           |
| `clay-500`               | `paper`                      | 3.10  | 3        | pass   | reduction border (non-text)                                                                |
| `ink-900`                | `clay-500`                   | 5.18  | 4.5      | pass   | existing hero CTA and step squares (replaced by gold in F4)                                |
| `clay-500`               | `pine-900`                   | 4.54  | 4.5      | pass   | existing hero eyebrow (replaced by gold-300 in F4)                                         |
| `line-strong`            | `paper`                      | 3.38  | 3        | pass   | control border                                                                             |
| `line-strong`            | `paper-raised`               | 3.64  | 3        | pass   | control border on cards                                                                    |
| `line-strong`            | `paper-sunken`               | 3.09  | 3        | pass   | control border in wells                                                                    |
| `positive`               | `paper`                      | 6.57  | 4.5      | pass   | positive text                                                                              |
| `positive`               | `paper-raised`               | 7.08  | 4.5      | pass   | positive text on cards                                                                     |
| `positive`               | `pine-100`                   | 5.91  | 4.5      | pass   | positive text on wash                                                                      |
| `caution`                | `paper`                      | 6.76  | 4.5      | pass   | caution text                                                                               |
| `caution`                | `paper-raised`               | 7.29  | 4.5      | pass   | caution text on cards                                                                      |
| `caution`                | `caution-100`                | 6.24  | 4.5      | pass   | caution badge, notice title                                                                |
| `ink-900`                | `caution-100`                | 14.86 | 4.5      | pass   | notice body                                                                                |
| `ink-700`                | `caution-100`                | 9.30  | 4.5      | pass   | notice body, secondary                                                                     |
| `critical`               | `paper`                      | 6.14  | 4.5      | pass   | error text, invalid border                                                                 |
| `critical`               | `paper-raised`               | 6.62  | 4.5      | pass   | error text in forms                                                                        |
| `critical`               | `critical-100`               | 5.59  | 4.5      | pass   | critical badge, error notice                                                               |
| `critical`               | `critical/10/paper`          | 5.19  | 4.5      | pass   | existing critical badge                                                                    |
| `critical`               | `critical/10/paper-raised`   | 5.58  | 4.5      | pass   | existing critical badge on card                                                            |
| `paper`                  | `critical`                   | 6.14  | 4.5      | pass   | danger button                                                                              |
| `paper/80/pine-900`      | `pine-900`                   | 9.49  | 4.5      | pass   | existing hero text (alpha)                                                                 |
| `paper/60/pine-900`      | `pine-900`                   | 5.91  | 4.5      | pass   | existing hero small text (alpha)                                                           |
| `pine-900/80/pine-100`   | `pine-100`                   | 7.21  | 4.5      | pass   | existing order-success text (alpha)                                                        |
| `gold-500`               | `paper-raised`               | 3.07  | 3        | pass   | accent button edge against a card (non-text)                                               |
| `gold-500`               | `paper`                      | 2.85  | 3        | FAIL   | PROHIBITED: accent button directly on paper (edge under 3:1)                               |
| `pine-900`               | `paper`                      | 14.13 | 3        | pass   | primary button edge (non-text)                                                             |
| `pine-200`               | `pine-900`                   | 10.15 | 3        | pass   | ghost button border on pine (non-text)                                                     |
| `pine-700`               | `line`                       | 6.77  | 1        | pass   | intensity scale, filled against empty segment (informative; the numeral carries the value) |
| `ink-500`                | `gold-100`                   | 6.23  | 4.5      | pass   | meta text on gold wash                                                                     |
| `ink-500`                | `pine-100`                   | 6.12  | 4.5      | pass   | meta text on pine wash                                                                     |
| `ink-700`                | `pine-100`                   | 9.06  | 4.5      | pass   | secondary text on pine wash                                                                |
| `ink-500`                | `clay-100`                   | 6.10  | 4.5      | pass   | meta text on reduction wash                                                                |
| `ink-300`                | `paper-raised`               | 5.43  | 4.5      | pass   | old price beside a reduced price                                                           |
| `sys-nespresso-original` | `sys-nespresso-original-100` | 7.52  | 4.5      | pass   | system badge: name on wash                                                                 |
| `sys-nespresso-original` | `paper-raised`               | 9.10  | 4.5      | pass   | system name on card                                                                        |
| `sys-nespresso-original` | `paper`                      | 8.44  | 4.5      | pass   | system name on page                                                                        |
| `sys-nespresso-original` | `paper-sunken`               | 7.74  | 4.5      | pass   | system name in well                                                                        |
| `paper-raised`           | `sys-nespresso-original`     | 9.10  | 4.5      | pass   | white text on solid system fill                                                            |
| `ink-900`                | `sys-nespresso-original-100` | 14.35 | 4.5      | pass   | ink text on system wash                                                                    |
| `sys-dolce-gusto`        | `sys-dolce-gusto-100`        | 6.64  | 4.5      | pass   | system badge: name on wash                                                                 |
| `sys-dolce-gusto`        | `paper-raised`               | 7.86  | 4.5      | pass   | system name on card                                                                        |
| `sys-dolce-gusto`        | `paper`                      | 7.29  | 4.5      | pass   | system name on page                                                                        |
| `sys-dolce-gusto`        | `paper-sunken`               | 6.69  | 4.5      | pass   | system name in well                                                                        |
| `paper-raised`           | `sys-dolce-gusto`            | 7.86  | 4.5      | pass   | white text on solid system fill                                                            |
| `ink-900`                | `sys-dolce-gusto-100`        | 14.67 | 4.5      | pass   | ink text on system wash                                                                    |
| `sys-a-modo-mio`         | `sys-a-modo-mio-100`         | 7.44  | 4.5      | pass   | system badge: name on wash                                                                 |
| `sys-a-modo-mio`         | `paper-raised`               | 8.91  | 4.5      | pass   | system name on card                                                                        |
| `sys-a-modo-mio`         | `paper`                      | 8.27  | 4.5      | pass   | system name on page                                                                        |
| `sys-a-modo-mio`         | `paper-sunken`               | 7.58  | 4.5      | pass   | system name in well                                                                        |
| `paper-raised`           | `sys-a-modo-mio`             | 8.91  | 4.5      | pass   | white text on solid system fill                                                            |
| `ink-900`                | `sys-a-modo-mio-100`         | 14.50 | 4.5      | pass   | ink text on system wash                                                                    |
| `sys-caffitaly`          | `sys-caffitaly-100`          | 6.39  | 4.5      | pass   | system badge: name on wash                                                                 |
| `sys-caffitaly`          | `paper-raised`               | 7.54  | 4.5      | pass   | system name on card                                                                        |
| `sys-caffitaly`          | `paper`                      | 7.00  | 4.5      | pass   | system name on page                                                                        |
| `sys-caffitaly`          | `paper-sunken`               | 6.41  | 4.5      | pass   | system name in well                                                                        |
| `paper-raised`           | `sys-caffitaly`              | 7.54  | 4.5      | pass   | white text on solid system fill                                                            |
| `ink-900`                | `sys-caffitaly-100`          | 14.72 | 4.5      | pass   | ink text on system wash                                                                    |
| `sys-lavazza-blue`       | `sys-lavazza-blue-100`       | 7.15  | 4.5      | pass   | system badge: name on wash                                                                 |
| `sys-lavazza-blue`       | `paper-raised`               | 8.49  | 4.5      | pass   | system name on card                                                                        |
| `sys-lavazza-blue`       | `paper`                      | 7.88  | 4.5      | pass   | system name on page                                                                        |
| `sys-lavazza-blue`       | `paper-sunken`               | 7.22  | 4.5      | pass   | system name in well                                                                        |
| `paper-raised`           | `sys-lavazza-blue`           | 8.49  | 4.5      | pass   | white text on solid system fill                                                            |
| `ink-900`                | `sys-lavazza-blue-100`       | 14.62 | 4.5      | pass   | ink text on system wash                                                                    |
| `sys-ese-pod`            | `sys-ese-pod-100`            | 6.86  | 4.5      | pass   | system badge: name on wash                                                                 |
| `sys-ese-pod`            | `paper-raised`               | 8.44  | 4.5      | pass   | system name on card                                                                        |
| `sys-ese-pod`            | `paper`                      | 7.83  | 4.5      | pass   | system name on page                                                                        |
| `sys-ese-pod`            | `paper-sunken`               | 7.18  | 4.5      | pass   | system name in well                                                                        |
| `paper-raised`           | `sys-ese-pod`                | 8.44  | 4.5      | pass   | white text on solid system fill                                                            |
| `ink-900`                | `sys-ese-pod-100`            | 14.11 | 4.5      | pass   | ink text on system wash                                                                    |
| `sys-beans`              | `sys-beans-100`              | 8.29  | 4.5      | pass   | system badge: name on wash                                                                 |
| `sys-beans`              | `paper-raised`               | 10.24 | 4.5      | pass   | system name on card                                                                        |
| `sys-beans`              | `paper`                      | 9.50  | 4.5      | pass   | system name on page                                                                        |
| `sys-beans`              | `paper-sunken`               | 8.71  | 4.5      | pass   | system name in well                                                                        |
| `paper-raised`           | `sys-beans`                  | 10.24 | 4.5      | pass   | white text on solid system fill                                                            |
| `ink-900`                | `sys-beans-100`              | 14.06 | 4.5      | pass   | ink text on system wash                                                                    |
| `paper-raised`           | `ink-900`                    | 17.36 | 3        | pass   | a white-only brand logo on its dark tile (non-text)                                        |
| `paper`                  | `espresso-900`               | 17.15 | 4.5      | pass   | text on espresso                                                                           |
| `paper-raised`           | `espresso-900`               | 18.48 | 4.5      | pass   | white text on espresso                                                                     |
| `espresso-200`           | `espresso-900`               | 11.43 | 4.5      | pass   | secondary text on espresso                                                                 |
| `espresso-200`           | `espresso-900`               | 11.43 | 3        | pass   | ghost button border on espresso (non-text)                                                 |
| `gold-300`               | `espresso-900`               | 9.82  | 4.5      | pass   | eyebrow, links and focus ring on espresso                                                  |
| `gold-500`               | `espresso-900`               | 6.00  | 4.5      | pass   | gold text on espresso                                                                      |
| `gold-500`               | `espresso-900`               | 6.00  | 3        | pass   | accent button edge, gold rule or icon on espresso (non-text)                               |

## Typography

**Display:** Literata, weight 600, `letter-spacing: -0.015em`, `text-wrap:
balance`. Headings only: `h1`, `h2`, `h3` in page chrome, panel titles, wizard
option labels. Loaded with its optical-size axis and drawn with
`font-optical-sizing: auto`, so every heading gets the design made for its
size: the display cut, finer and higher in contrast, at 40 px and up; the text
cut in a 20 px panel title. Only the weights in use are loaded.

**Accent:** Literata italic, weight 500, for one phrase on a page: the hero
title's last words, in `gold-300` on `pine-900`. Nowhere else, never on paper,
never on a whole sentence.

**Body:** Inter. Everything a customer reads to decide: product names, prices,
facts, labels, controls, paragraphs.

Both carry Cyrillic. That is a requirement, not a preference.

### Scale

The token scale in `globals.css` is the only one. Root size is 16 px.

| Token        | Size  | Line height |
| ------------ | ----- | ----------- |
| `text-2xs`   | 11 px | 16 px       |
| `text-xs`    | 12 px | 18 px       |
| `text-sm`    | 13 px | 20 px       |
| `text-base`  | 15 px | 24 px       |
| `text-input` | 16 px | 24 px       |
| `text-lg`    | 17 px | 26 px       |
| `text-xl`    | 20 px | 28 px       |
| `text-2xl`   | 24 px | 31.2 px     |
| `text-3xl`   | 31 px | 36.8 px     |
| `text-4xl`   | 40 px | 44 px       |
| `text-5xl`   | 52 px | 54.4 px     |
| `text-6xl`   | 64 px | 66.6 px     |

### Hierarchy

| Role                   | Classes                                                                            | Where                                                |
| ---------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Hero title             | `font-display text-3xl md:text-6xl font-semibold leading-[1.08] md:leading-[1.04]` | Home `h1` only; 64 px from `md`.                     |
| Page title             | `font-display text-2xl md:text-4xl font-semibold`                                  | `h1` on listing, product, wizard, content pages.     |
| Section title          | `font-display text-2xl md:text-3xl font-semibold`                                  | `h2` (the `SectionHeading` primitive).               |
| Panel title            | `font-display text-lg md:text-xl font-semibold`                                    | `h2`/`h3` inside a panel, tile or empty state.       |
| Lead                   | `text-lg text-ink-700`, max 60ch                                                   | One paragraph under a page or hero title.            |
| Body                   | `text-base text-ink-700`, max `--container-measure` (68ch)                         | Paragraphs, descriptions.                            |
| Product name (card)    | `font-sans text-sm font-medium text-ink-900`                                       | `h3` in a product card.                              |
| Price                  | `text-lg font-semibold tabular-nums text-ink-900`                                  | Card.                                                |
| Price, product page    | `text-3xl font-semibold tabular-nums text-ink-900` (Inter, not Literata)           | Product page.                                        |
| Price per cup / per kg | `text-xs font-medium tabular-nums text-pine-700` (card), `text-sm` (product page)  | Directly under the price.                            |
| Control                | `text-base font-medium` (`text-sm` at size `sm`)                                   | Buttons, navigation links.                           |
| Field text             | `text-input`                                                                       | `input`, `select`, `textarea`.                       |
| Meta                   | `text-xs text-ink-500`                                                             | Captions, helper text, breadcrumbs.                  |
| Label                  | `text-2xs font-semibold tracking-[0.06em] uppercase text-ink-500`                  | Eyebrows, brand line, badge text, table group heads. |
| Count                  | `text-2xs tabular-nums text-ink-300`                                               | Facet and navigation counts.                         |

### Named rules

**The Sans For Deciding Rule.** Product names and prices are Inter. Product
names mix Cyrillic, Latin and numerals in one string ("Капсули Nespresso Rema
Caffè Arabica Gold 10 бр.") and run to three lines on a phone; a serif at 13 px
does not survive that. Literata is for the shop's own voice — headings.

**The Tabular Rule.** Every price, price per cup, price per kilogram, count,
intensity numeral and pack size is `tabular-nums`.

**The Unit Rule.** A figure is never shown without its unit or its scale:
"5,60 €", "0,35 € на чаша", "39,80 € / кг", "8 от 12", "16 бр.", "1 кг".

**The Eleven Pixel Floor Rule.** Nothing is set below `text-2xs` (11 px).

**The Sixteen Pixel Field Rule.** Form fields use `text-input` (16 px). Below
that, iOS Safari zooms the page when the field takes focus.

**The No Uppercase Sentences Rule.** Uppercase is for labels of one to three
words. A reason phrase, a caveat or a system name is never uppercased. System
and brand names keep their own capitalisation everywhere.

**The Heading Order Rule.** One `h1` per page. Levels are never skipped. A
product name in a grid is an `h3` when the grid has an `h2` above it and an
`h2` when it does not.

## Layout

**Shell.** `.shell`: max width 1180 px (`--container-shell`), centred, side
padding 16 px below `md` and 32 px from `md`. Every band's content sits in a
shell; band backgrounds run edge to edge.

**Breakpoints.** Tailwind defaults: `sm` 640, `md` 768, `lg` 1024, `xl` 1280.
Designs are specified at 390 px (phone) and 1366 px (desktop) and must not
scroll horizontally at 320 px. Every page is checked at 320, 360, 390, 414,
768, 1024, 1280 and 1440 px (see "Checking a layout" below). Below `lg` a
screen is assumed to be touched: that is where the touch sizes below apply.

**Vertical rhythm.**

| Use                        | Value                                      |
| -------------------------- | ------------------------------------------ |
| Section padding            | `py-12` (48 px), `md:py-16` (64 px)        |
| Hero padding               | `py-10`, `md:py-16`                        |
| Section title to content   | `mb-6` (24 px)                             |
| Between panels in a column | `gap-6` below `md`, `gap-8` from `md`      |
| Inside a panel             | `p-4` below `md`, `p-5` or `p-6` from `md` |
| Inside a product card body | `p-3` below `md`, `p-4` from `md`          |

Spacing uses the 4 px Tailwind scale. No arbitrary pixel values for spacing.

**Bands.** Sections alternate by tone, not by box: `paper` by default,
`paper-sunken` for the wizard entry and the footer, `paper-raised` for the
newsletter band, `pine-900` for the hero,
`espresso-900` for the Vending Zone band, `clay-100` for promotions. Adjacent
bands of the same tone are separated by a `border-t border-line`. Two dark
bands never stack.

**The frame's foot.** The space between a page and what follows it is the
frame's: `mt-20` above the newsletter band and the footer, which sit together
in one wrapper (`data-frame-foot`). A page whose last section is a full-bleed
band of its own (the home page's Vending Zone, marked `data-ends-on-band`)
meets the frame edge to edge instead (`globals.css`).

**Grids.**

| Grid                              | Columns                      | Gap                                        |
| --------------------------------- | ---------------------------- | ------------------------------------------ |
| Product grid, full width          | 2, `md:` 3, `lg:` 4          | `gap-x-3 gap-y-6`, `md:gap-x-5 md:gap-y-8` |
| Product grid beside a filter rail | 2, `md:` 3, `lg:` 3, `xl:` 3 | same                                       |
| System tiles                      | 2, `md:` 3, `lg:` 4          | `gap-3`, `md:gap-4`                        |
| Product page top                  | 1, `lg:` 2 equal columns     | `gap-8`, `lg:gap-12`                       |
| Listing                           | 1, `lg:` `240px 1fr`         | `lg:gap-8`                                 |

Grid children are `li` elements with `h-full` cards, so every card in a row is
the height of the tallest.

**Measure.** Running text is capped at `--container-measure` (68ch). Lead
paragraphs at 60ch.

**The Reserved Space Rule.** Anything that arrives late or may be absent keeps
its box: images carry an aspect ratio, optional card rows keep their height,
buttons keep their width while pending. Layout shift is a defect with a budget
(CLS under 0.1).

**The Min Height Rule.** Controls are sized with `min-h-*` and padding, not a
fixed `h-*`, so enlarged text grows the control instead of overflowing it.

**The Touch Target Rule.** Below `lg`, everything a finger is meant to hit —
a button, a chip, a field, a filter row, a footer link, a breadcrumb step, a
link that stands on a line of its own — is at least 44 px tall: `min-h-11`,
and its desktop size from `lg` (`lg:min-h-9`, `lg:min-h-10`). A link inside
running text is exempt (it is part of the sentence). Where a standalone
inline link cannot grow without moving the text around it (a heading's link,
a link in a table cell, the announcement bar's phone number), it takes
vertical padding instead (`py-2` to `py-3.5`): on an inline box padding
widens what can be hit without moving a line. Not where two such links sit
on neighbouring lines: their padded boxes would overlap and the lower would
take the upper's taps.

**The Unbroken Label Rule.** A control's label never wraps: buttons and chips
are `whitespace-nowrap`. Where a label is longer than the room it is given,
the control grows, or the layout changes around it — it stacks, takes the
full width, or (for a label that names a count and a system, „Вижте всички
35 продукта за Lavazza A Modo Mio“) becomes a text link, which may wrap —
never the text. Below `sm` a lone full-width action keeps only 12 px of side
padding (`px-3 sm:px-6` on size `lg`), which is what lets „Намерете кафе за
вашата машина“ fit at 320 px.

**The Whole Number Rule.** A phone number is one unit: every `tel:` link is
`white-space: nowrap` (`globals.css`, base layer), in running text too —
„+359 897 943 / 424“ across two lines reads as two numbers.

**The Meta Rule.** Meta text beside a label — a count, a price, a state —
never gets a column of its own and never breaks inside (`whitespace-nowrap`).
Where it goes is decided by the width of the thing it sits in, not the
window: the card is a size container (`@container`), and from `@md` (28rem of
card) the note sits to the right of the label, level with its first line,
while the label wraps beside it; narrower, it goes under the label on its own
line. The same card is full width on a phone and half a two-column grid on a
laptop, so a window breakpoint would get one of the two wrong. The wizard's
options and toggles and the newsletter form follow it.

**Checking a layout.** A throwaway Playwright script loads every page type at
the eight widths above and reports, for each: horizontal scroll and the
element that causes it; text clipped or sticking out of its box; a control
whose label wraps; a short label or count that breaks; a target under 44 px
below `lg`; an image drawn at another aspect ratio than its own; text that
collides with other text. It also saves the screenshots, which are looked at:
a measurement finds a cut-off „12 от / 13“, not a page that reads badly.

## Elevation

Flat by default. Three devices, in order of preference:

1. **Tone.** `paper-sunken` → `paper` → `paper-raised`.
2. **Hairline.** `border border-line` around cards and panels; `border-line-strong`
   around controls.
3. **Shadow**, only for things that sit above the page:

| Token          | Value                                          | Use                                                                  |
| -------------- | ---------------------------------------------- | -------------------------------------------------------------------- |
| `shadow-raise` | `0 1px 2px oklch(0.22 0.025 60 / 0.07)`        | A product card or tile on hover and focus-within. Nothing at rest.   |
| `shadow-float` | `0 8px 28px -12px oklch(0.22 0.025 60 / 0.24)` | Dropdown panel, typeahead list, mobile drawer, filter sheet, dialog. |

Overlays that cover the page (drawer, sheet, dialog) add a scrim of
`bg-ink-900/40`.

Z-order: sticky header 40; dropdown and typeahead 50; drawer, sheet and dialog
50 with their scrim; skip link 100.

**The contact shadow.** A cut-out pack standing on its well casts a soft
elliptical shadow at its foot: a radial gradient of `ink-900` at up to 30 %,
about a seventh of the pack's width tall, with no edge. It is part of the
picture, not elevation, and it is the only shadow at rest. On a dark ground it
is black at up to 55 %.

**The No Resting Shadow Rule.** Nothing on the page has a shadow until the
customer interacts with it, except a pack's contact shadow.

**The No Nested Cards Rule.** A bordered panel does not go inside a bordered
panel. Use a hairline divider or a tone step.

## Shape

| Token        | Radius | Use                                                                        |
| ------------ | ------ | -------------------------------------------------------------------------- |
| `rounded-xs` | 2 px   | Badges, the system badge, checkboxes, step numerals, intensity track ends. |
| `rounded-sm` | 4 px   | Buttons, inputs, selects, chips, navigation rows, thumbnails.              |
| `rounded-md` | 6 px   | Cards, packshot wells, panels, tiles, dropdown panels.                     |
| `rounded-lg` | 10 px  | The top corners of the filter sheet, dialogs. Nothing else.                |

- No control or container is pill-shaped or circular. Drawings — beans, cups,
  a cup ring, a spill — keep their natural shapes.
- Borders are 1 px. The only 2 px strokes are the focus ring, the selected
  gallery thumbnail and the underline of the active navigation item. The only
  thicker stroke is the 4 px system edge on a system tile.
- Icons are 1.5 to 2 px stroked line drawings on a 16, 20 or 24 px grid, in
  `currentColor`, inline SVG with `aria-hidden`. No icon font, no emoji, no
  filled or two-tone icons. Drawings (see "Imagery") are not icons: they are
  filled, in the drawing tones, and never stand for a control.
- A selected state swaps fill or border colour. It does not add a ring, grow or
  move.

## Motion

Motion marks three things and nothing else: **arrival** (a pack set down, a
section coming into view — once), **feedback** (what the customer did took
effect) and **progress** (a wait is being worked on). One loop is ambient — the
steam — and it stops whenever nobody can see it.

| Kind       | What moves                                                                                                    | How                                                                                 |
| ---------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| State      | Colour, border and background of a control                                                                    | `transition-colors`, 150 ms                                                         |
| Overlay    | Drawer and sheet                                                                                              | translate and opacity, 200 ms, `ease-out`                                           |
| Hover      | A pack rises 5 px while its shadow widens and softens; a capsule drawing tips 10°. On devices that hover only | CSS transition, 280 ms, inside `@media (hover: hover)`                              |
| Arrival    | The hero's packs are set down, beans drop, steam starts — on load, once, within 1.2 s                         | CSS keyframes                                                                       |
| Arrival    | Tiles and drawings below the fold rise into place as they enter the viewport                                  | CSS scroll-driven animation (`animation-timeline: view()`), inside `@supports`      |
| Feedback   | A bean arcs from „Добави“ to the header cart, which nudges and counts up                                      | Web Animations API, started after the cart has changed                              |
| Feedback   | The product page's intensity track fills segment by segment, the first time it is seen                        | CSS scroll-driven animation                                                         |
| Feedback   | The cup fills and steams when an order is sent                                                                | CSS keyframes                                                                       |
| Progress   | The home page's ordering-steps curl draws itself as it crosses the middle of the screen                       | `stroke-dashoffset`, scroll-driven                                                  |
| Ambient    | Steam over a cup                                                                                              | CSS keyframes, paused off-screen                                                    |
| Navigation | A card's pack becomes the product page's photograph                                                           | View Transitions API, behind Next's `viewTransition` flag; elsewhere the page swaps |

Where `animation-timeline` is not supported (Firefox, today) the element is
simply in place: scroll-driven motion is an enhancement, never a condition for
seeing anything. A scroll-driven element moves into place and never fades: it
is at full opacity throughout. It used to rise from 15 % opacity, and an
element waiting below the fold sits at the start of its animation, so its
text was at a failing contrast to anyone who read it there — on 20 October
2026 Lighthouse, which does not scroll, measured the system tiles at 1.3:1
(6.4:1 and better at rest) and took the home page's accessibility score to 90.

**Never.** A carousel or marquee that moves by itself, parallax, scroll
hijacking or a smooth-scroll library, numbers that count up, scrambled text, a
cursor follower, a video or Lottie hero, an image that zooms, and an animation
library. Everything here is CSS, the Web Animations API or the View Transitions
API, and costs no JavaScript on the first load but the few lines that switch
scroll-driven motion on after it ("The Quiet Load Rule").

### The Web Vitals rules

Each rule names what it protects. They hold for every motion on every page.

- **The Still LCP Rule** (LCP). A page's likely LCP element never starts
  invisible: Chrome ignores a paint at zero opacity, so a fade-in delays LCP by
  its own length. Those elements are the hero title and lead, the tallest hero
  pack, the first card photo of a listing and the product gallery photo. They
  may move by transform; they never fade.
- **The Drawn Decoration Rule** (LCP). Decoration is inline SVG or CSS: no
  request, and never an LCP candidate. A raster decoration, if one is ever
  added, is lazy, below the fold, `fetchpriority="low"`, in a box of fixed size.
- **The Compositor Rule** (CLS, INP). Only `transform` and `opacity` are
  animated, and `stroke-dashoffset` on a drawing of a few hundred pixels.
  Never `width`, `height`, `top`, `left`, `margin` or `padding`: layout shift
  counts moved layout, and a transform moves none.
- **The No Motion Script Above The Fold Rule** (INP, LCP). Motion in the first
  screen is CSS. JavaScript motion starts on an interaction, after the state it
  reports has been committed, and imports nothing.
- **The Quiet Load Rule** (LCP, FCP). Scroll-driven motion starts after the
  page has loaded: every `animation-timeline: view()` rule waits for
  `:root[data-motion]`, which `MotionGate` sets on the first idle moment
  after `load` (`test/motion-css.test.ts` holds every such rule to it). A
  `view()` timeline present while the page loads put the home page's LCP
  back by about 500 ms, and a listing's first paint by 100 to 160 ms, on the
  budget's phone; switched on after load it costs neither. For the same
  reason a scroll-driven effect is never repeated across a listing: an
  intensity track pours on the product page only, and is simply full on a
  card. The newsletter band's check waits the same way before it watches for
  the band to come near (Newsletter band, "Behaviour"). The same moment
  fetches the search field's typeahead, unless the visitor reaches for the
  field first (`lib/after-load.ts`): simulated slow 4G charges the first
  paint for every byte requested before it. Only a control that works
  without its code may wait for it this way. The menu must open on the tap,
  so the drawer is part of the page's own code.
- **The Unseen Loop Rule** (INP, battery). The steam pauses when it leaves the
  viewport (an `IntersectionObserver` sets `animation-play-state`) and when the
  tab is hidden. No other loop exists.
- **The Instant Not Missing Rule** (access). Under `prefers-reduced-motion:
reduce` the global rule in `globals.css` stops every animation, and
  JavaScript checks the same media query: everything jumps to its end state.
  The cart still counts up, the confirmation still appears, the steam is drawn
  still.
- **The Brief Will-change Rule** (memory). `will-change` is set when an
  animation starts and removed when it ends; never in a stylesheet for an
  element at rest.
- **The Measured Rule.** `pnpm measure:budgets` runs before and after every
  change that adds motion or imagery, against the same build and data, and the
  numbers go in "Budgets". So does `pnpm measure:lighthouse` for any change
  that adds script, a font or a preload to every page: it scores the page as
  PageSpeed Insights does, and that model charges every byte asked for before
  the first paint, which a real Fast 4G link barely notices.

## Imagery

Three kinds of image, and no others.

**1. Packshots.** The product's own photographs, the only photographs on the
storefront.

- **Cut out.** Each photograph is cut out to transparency when it is imported:
  by BRIA RMBG 2.0, run by fal, then checked against the photo itself in
  `tools/cutout` — a ground check that brings back anything of the pack the
  model missed and notices a reflection, a shadow or the backdrop it kept for
  the pack, and puts back a pod's "x100" count badge the model dropped (the
  count is kept, as in the photo), and a shape
  check that fills a cut reaching deep into a pack (a pack is solid) — and the
  white edge taken out. A cut-out goes live by itself when no check had to
  change or question it; anything else waits for a person in the admin, and a
  rejected cut-out is not made again unless it is redone by name.
- **Standing.** A cut-out stands on its well, trimmed to its own edges, at one
  scale for every pack in a grid, with its contact shadow (see "Elevation").
  The well is `well` fading to `paper-sunken` at its foot, so the pack has
  something to stand on; on a dark ground it stands on the ground itself.
- **The fallback.** A pack with no approved cut-out sits on `well` exactly as
  photographed, as before. Both treatments sit in the same grid and keep the
  same box: which one a pack gets never moves anything.

**2. Our drawings.** Inline SVG in the drawing tones, `aria-hidden`, a few
hundred bytes each.

| Drawing    | Where                                                                      |
| ---------- | -------------------------------------------------------------------------- |
| The curl   | Steam over every cup; the line joining the home page's ordering steps      |
| Beans      | Around the hero's packs; into the cart; beside the beans shelf             |
| A cup      | The hero; „order sent“                                                     |
| Crema      | The wizard's entry and its result                                          |
| A cup ring | The 404 page                                                               |
| A spill    | Empty states: an empty cart, a search with nothing found, an empty listing |
| Capsules   | Our capsule diagrams and system icons, unchanged (see "System icon")       |

**The curl** is the mark's own: the crease of the bean in the logo rising into
steam. It is the shop's one graphic device.

**3. Brand logos,** unchanged (see "Brand logo").

**Never.** A photograph of beans, cups, coffee or people; stock or generated
imagery; a drawing that stands in for a product, shows a brand, or shows a
system's capsule other than through our diagrams.

## Components

Each component lists its anatomy, tokens, states, phone behaviour, and what it
must never do. "Phone" means below `md` (768 px).

### Buttons

`Button` and `ButtonLink` in `primitives.tsx`. One shape, six variants.

**Shape.** `inline-flex items-center justify-center gap-2 rounded-sm font-medium
whitespace-nowrap transition-colors`. Icon, when present, is 16 px and precedes
the label. The label never wraps (see "The Unbroken Label Rule").

| Size | Min height                            | Padding             | Type        | Use                                         |
| ---- | ------------------------------------- | ------------------- | ----------- | ------------------------------------------- |
| `sm` | `min-h-11` 44 px, `lg:min-h-10` 40 px | `px-3 py-1.5`       | `text-sm`   | Section actions, toolbar, the card control. |
| `md` | `min-h-11` 44 px                      | `px-5 py-2.5`       | `text-base` | Default.                                    |
| `lg` | `min-h-12` 48 px                      | `px-3 sm:px-6 py-3` | `text-base` | Hero and order form.                        |

| Variant     | Rest                                                     | Hover                                | Use                                                          |
| ----------- | -------------------------------------------------------- | ------------------------------------ | ------------------------------------------------------------ |
| `primary`   | `bg-pine-900 text-paper`                                 | `bg-pine-700`                        | The main action of a section on a light ground.              |
| `accent`    | `bg-gold-500 text-ink-900 font-semibold`                 | `bg-gold-600`; on pine `bg-gold-300` | The single most important action in a viewport. New variant. |
| `secondary` | `border border-line-strong bg-paper-raised text-ink-900` | `bg-paper-sunken`                    | Alternative actions; the card's add-to-cart control.         |
| `ghost`     | `text-ink-700`                                           | `bg-paper-sunken text-ink-900`       | Tertiary actions, icon buttons.                              |
| `danger`    | `bg-critical text-paper`                                 | `bg-critical` at 90% opacity         | Destructive admin actions only.                              |
| `on-pine`   | `border border-pine-200 text-paper`                      | `bg-pine-700`                        | The secondary action on a `pine-900` band.                   |

`on-pine` is the secondary action on `pine-900`, as a named variant rather than
something `secondary` turns into inside `.on-pine`: a white card can sit on a
pine band, and its secondary button must stay dark on white.

**States.**

- _Focus:_ the global ring — 2 px `pine-700`, 2 px offset. Inside `.on-pine` it
  is `gold-300`. Never removed.
- _Active:_ same as hover. No scale.
- _Disabled:_ `bg-paper-sunken text-ink-500 cursor-not-allowed` (6.24:1), with
  its edge an inset ring in `line` rather than a border, so a button that goes
  disabled while its form submits keeps its exact width. Not opacity. Prefer not rendering a control that
  can never be used.
- _Pending:_ the label changes to "Изпраща се…", `aria-busy="true"`, the button
  is disabled and keeps its width (`min-w-40` on the order button; on the
  newsletter button both labels are laid out in one grid cell and one is
  `invisible`, so the button is as wide as the longer of the two).

**Phone.** A lone primary or accent action is `w-full`. Two actions stack, the
main one first.

**Never.** Two `accent` buttons in one viewport. An `accent` button on `paper`
or `paper-sunken`. A label on two lines. A button without a text label, unless
it has `aria-label` and is at least 40 by 40 px (44 by 44 below `lg`). A `<div>` or `<span>` acting as a button. A link
styled as a button that performs an action, or the reverse.

### Inputs

**Anatomy.** Label above, field, then helper or error text below.

- _Label:_ `mb-1 block text-sm font-medium text-ink-900`. A required field adds
  `<span aria-hidden class="text-critical"> *</span>` and the field carries
  `required` — for assistive technology, which announces it; the form's
  `noValidate` keeps the browser from acting on it (see "Validation").
- _Field:_ `min-h-12 w-full rounded-sm border border-line-strong bg-paper-raised
px-3 text-input text-ink-900 placeholder:text-ink-300`. A secondary field
  inside a disclosure may be `min-h-11`. `textarea` adds `py-2`.
- _Disclosure for optional fields_ (the order form's „Добавете имейл или
  бележка (по избор)“): a `summary` in `text-sm text-pine-700`, `min-h-11`,
  led by a 16 px chevron that turns a quarter when open — a disclosure says
  that it opens. Its label may take two lines in a narrow column; „(по избор)“
  stays whole.
- _Helper:_ `mt-1 text-xs text-ink-500`.
- _Select:_ the native element with the same classes. No custom listbox.
- _Checkbox as a link_ (filters): an 18 px box, `rounded-xs border
border-line-strong bg-paper-raised`; checked `border-pine-900 bg-pine-900
text-paper` with a 2.5 px check mark.

**States.**

- _Hover:_ `border-ink-500`.
- _Focus:_ `border-pine-700` and the global focus ring. `outline-none` is not
  used on a field.
- _Invalid:_ `aria-invalid="true"`, `border-critical`, and beneath it
  `<p id="…-error" class="mt-1 text-sm text-critical">` tied by
  `aria-describedby` (`FieldError`, `components/forms/field-error.tsx`). The
  message says what to do: "Въведете телефонен номер с поне 9 цифри."
- _Disabled:_ `bg-paper-sunken text-ink-500`.

**Validation.** Every form a person fills in — the cart's order form (the only
order form), the contact form and the enquiry forms built on
it, the newsletter band, the unsubscribe button and the admin panel's forms —
works the same way
(`components/forms/use-schema-form.ts`):

- _One schema per form,_ in `lib/forms/schemas.ts` (storefront) or
  `lib/forms/admin-schemas.ts` (panel). The server action validates every
  submission with it, and the form validates with the same object in the
  browser (react-hook-form with `@hookform/resolvers/zod`). A rule and its
  message exist once; a message reads the same whichever side found the
  problem.
- _No browser bubbles._ The `<form>` carries `noValidate`. `type`, `required`
  and `maxLength` stay on the fields for the keyboard, assistive technology and
  typing, but the browser never stops a submission or shows its own message,
  in its own language and style, ahead of ours.
- _On the press._ Pressing the button (or Enter) checks the whole form. Every
  invalid field shows its message beneath it, the result line says „Поправете
  отбелязаните полета и изпратете отново.“ (the newsletter, with one field,
  shows the field's message there), focus moves to the first invalid field in
  page order — opening the order form's disclosure when that is where it is —
  and nothing is sent. After that first press a field re-checks as it is
  corrected, so a message goes away the moment it is fixed — on the newsletter
  band too when the press was made before its check had arrived (Newsletter
  band, "Behaviour"). Nothing is checked while a person is still typing for the
  first time.
- _The server decides._ A valid form is posted to its server action, which
  validates again. Its field messages land under the same fields, and focus
  moves to them; a refusal of the whole request (the rate limit, a product
  that is gone, a failed send) goes in the form's result line. What was typed
  stays in the fields.
- _Without JavaScript_ the form is a plain POST to the same action. The page
  comes back drawn from the action's answer: the same messages under the same
  fields, `aria-invalid` set, the disclosure open if the error is inside it, and
  what was typed put back in the fields.
- _Messages_ are Bulgarian, polite plural, and say what to do: „Въведете…“,
  „Напишете…“, „Изберете…“, „Съкратете … до N знака.“ A field the page fills
  in itself (a product, a token) can only be wrong in a hand-made post, and its
  message says to reload. The honeypot is never checked in the browser: a bot
  that fills it is answered by the server as if it had succeeded.
- _Pending:_ from the press until the answer the button is disabled and
  `aria-busy`, and a second press sends nothing (see Buttons, Pending).

**Phone.** Fields are full width and stack. `type`, `inputMode` and
`autoComplete` are always set (`tel`, `email`, `name`).

**Placeholders** are Bulgarian and say what to type („Вашият имейл адрес“).
An example of a format starts with „Напр.“ („Напр. 0888 123 456“), so it is
never mistaken for a value already filled in.

**Never.** A placeholder used as the label, or one in English. An error shown
by colour alone. A field below 16 px text. Validation that exists only in the
browser. A browser validation bubble. A rule written twice, once for the
browser and once for the server. A message that only says something is wrong
(„Невалиден телефон“) instead of what to do.

### Chips

Three kinds, all `ChipLink` in `primitives.tsx` — no page writes a chip's
classes by hand. All: `inline-flex items-center gap-1.5 rounded-sm border
text-sm whitespace-nowrap`, `min-h-11` (44 px) below `lg` and `lg:min-h-9`
(36 px) from it, `px-3`. A chip is one unit: its label and count never wrap
inside it; a row of chips wraps between chips, or scrolls.

| Kind          | Rest                                                                         | Hover                         | Selected                                                        |
| ------------- | ---------------------------------------------------------------------------- | ----------------------------- | --------------------------------------------------------------- |
| Choice        | `border-line bg-paper-raised text-ink-900 font-medium`                       | `border-pine-500`             | `border-pine-900 bg-pine-900 text-paper`, `aria-current="page"` |
| Active filter | `border-line-strong bg-paper-raised text-ink-700`                            | `border-ink-900 text-ink-900` | —                                                               |
| Answer        | as active filter, with a `label` prefix in `text-2xs uppercase text-ink-500` | same                          | —                                                               |

- A choice chip is a link to another listing, or to a section of the page: a
  system under "Капсули", a machine model on a product page, a system's
  section on a landing. A count follows the label as `text-2xs tabular-nums
text-ink-300` (`text-pine-200` when selected), with what it counts in
  `sr-only` (`countLabel`, " продукта"). A system's icon, 16 px (see
  "System icon"), goes before the label (`leading`), with `data-system` on
  the chip.
- An active-filter chip is a link that removes one filter. It ends in a 12 px
  "×" icon and `<span class="sr-only">— премахни филтъра</span>`.
- An answer chip (wizard) links back to the question that set it and ends in
  `<span class="sr-only">— промяна на отговора</span>`.

**Phone.** Chips wrap. A row of chips longer than two lines — the systems
under "Капсули", a landing's sections, the wizard's answers — becomes a single
scrolling row running to the screen's edges: `relative -mx-4 flex snap-x
scroll-px-4 overflow-x-auto px-4`, each chip `shrink-0 snap-start`. The
scroll padding is what keeps the first chip off the edge: without it the
snap pulls the first chip flush against the screen. `relative` contains the
chips' `sr-only` text, which would otherwise widen the page. The selected chip
is scrolled into view by being first in source order.

**Never.** A hover that turns a chip red: removing a filter is not destructive.
A chip that is not a link or a button. A system chip without the system's name.

### Badges

`Badge` in `primitives.tsx`. `inline-flex items-center rounded-xs px-1.5
min-h-5 text-2xs font-semibold tracking-[0.06em] uppercase`. Not interactive.

| Tone        | Classes                         | Ratio | Use                                              |
| ----------- | ------------------------------- | ----- | ------------------------------------------------ |
| `neutral`   | `bg-paper-sunken text-ink-700`  | 9.24  | Pack size, "Изчерпан", "Попитайте ни".           |
| `positive`  | `bg-pine-100 text-pine-900`     | 12.71 | "В наличност", "Ново".                           |
| `caution`   | `bg-caution-100 text-caution`   | 6.24  | "По поръчка".                                    |
| `critical`  | `bg-critical-100 text-critical` | 5.59  | Admin only.                                      |
| `reduction` | `bg-clay-600 text-paper-raised` | 7.26  | "−15%". The existing tone name `accent` is this. |

A **reason** (wizard) is a phrase, not a label: same shape, `bg-pine-100
text-pine-900`, sentence case, `font-medium`, no letter-spacing, `text-xs`.

Availability, one mapping everywhere:

| Value          | Text         | Tone       | On a card                     |
| -------------- | ------------ | ---------- | ----------------------------- |
| `in_stock`     | В наличност  | `positive` | Not shown — it is the norm.   |
| `preorder`     | По поръчка   | `caution`  | Shown, top right of the well. |
| `out_of_stock` | Изчерпан     | `neutral`  | Shown, top right of the well. |
| `unknown`      | Попитайте ни | `neutral`  | Shown, top right of the well. |

**"Ново"** is a claim the data holds: first seen in the last 30 days, and not
with an import of the catalog (`isRecentArrival` in `lib/catalog/price-sql.ts`).
It sits top left of the well, where the reduction badge sits; a reduced product
shows the reduction there instead, so a pack never carries more than two
badges.

**Never.** A badge for a claim the data does not hold ("Топ", "Препоръчано",
"Био"). More than two badges over one packshot. A badge as the
only carrier of a fact a screen reader needs — it is real text, so it is read.

### System badge

Names the brewing system a product belongs to. The most important label in the
shop: it answers "does this go in my machine?"

**Anatomy.** `<span data-system={id}>`: the system's icon, then the system's
name.

```
[◘ Dolce Gusto]
```

- _Container:_ `inline-flex max-w-full items-center rounded-xs
bg-(--system-wash) px-1.5 text-(--system)`, `gap-1` at `sm` and `gap-1.5` at
  `md`.
- _Icon:_ `SystemIcon` (see "System icon"), `aria-hidden`.
- _Name:_ `truncate font-semibold`, the system's `name` from
  `BREWING_SYSTEMS`, in its own capitalisation. Never uppercased.

| Size | Min height | Type       | Icon  | Where                                        |
| ---- | ---------- | ---------- | ----- | -------------------------------------------- |
| `sm` | 20 px      | `text-2xs` | 12 px | Product card, typeahead row, recommendation. |
| `md` | 24 px      | `text-xs`  | 16 px | Product page, facts table, listing header.   |

The small badge's icon is 12 px and its gap 4 px because a card on a 320 px
phone gives the badge 112 px: „Кафе на зърна“ fits beside a 12 px icon and
would not beside a 14 px one. The longest names („Nespresso Original“,
„Lavazza A Modo Mio“) truncate there, as they did beside the old square.

**States.** Static on a card (the card is already one link). On the product
page and in the facts table it is a link to the system's listing: hover
underlines the name, focus shows the global ring. The link is a 44 px target
below `lg` while the badge keeps its 24 px: the link is the badge's
transparent frame, `min-h-11 lg:min-h-6` on the product page's brand line
(`target="grow"`), and in a table cell, where growing would push the value
away from its label, `py-2.5 -my-2.5`, which hands the height back to the
layout (`target="pad"`).

**Data.** The system is resolved from the product's categories through
`BREWING_SYSTEMS` (`categorySlugs` and `categorySourceKeys`). A product that
resolves to no system shows no badge; the row keeps its height on a card.

**Phone.** Same. It truncates with an ellipsis before it wraps.

**Never.** The icon or the colour without the name. A system owner's logo,
logotype or trade dress. The word "оригинални". A system badge on a product
whose system was guessed from its name.

### System icon

`SystemIcon` in `components/catalog/system-icon.tsx`; the shapes in
`components/catalog/system-icons.ts`. The mark before a brewing system's name,
wherever a system is named as a system: the header's „Капсули по система“
list and the mobile drawer's, the system badge, system chips (a category's
subcategories, a landing's sections, a brand page's shelves), the system
filter options and the system's active-filter chip, and the home page's
system tiles.

**What it is.** Our own drawing of the system's capsule, never the system
owner's mark. Most capsules in a system's section are made by others to fit
it; Nestlé's or Lavazza's logo beside them would claim an endorsement
(`PRODUCT.md`). The shape is computed from the outlines the machine finder
draws (`components/wizard/capsule-outlines.ts`, in millimetres, with their
sources), so the icon and the "recognise your capsule" drawing are the same
capsule:

- A capsule is its side silhouette, lid up, scaled to the icon's 20-unit width
  with its own proportions: Nespresso deep and tapering, Dolce Gusto with its
  stepped base and outlet, A Modo Mio shallow, Caffitaly with its groove,
  Lavazza Blue a tub with a flat base.
- The ESE pod is its view from above, the view that tells it apart: the
  pressed coffee as a disc at its 44 mm, the paper edge as a ring at its own
  radius.
- Beans have no outline; their icon is a coffee bean leaning right, its crease
  cut out, drawn in the same manner.

**Derivation.** On a 20 × 16 grid, one unit a pixel at the 16 px size. A rim
(0.3 to 0.6 units in the data) is thickened downwards to one unit so it is
seen; Caffitaly's groove is a one-unit cut through the body; points the eye
cannot place at this size are dropped (Douglas–Peucker, 0.3 units). Widths,
heights and the run of every wall are the outline's;
`test/system-icons.test.ts` checks each icon's height to width against its
capsule's.

**Colour.** Solid, `fill-(--system)`: the system's solid on its wash (the
badge, the tile) or on paper (a row, a chip), 6.39:1 at the lowest
(Caffitaly), against the 3:1 a graphic needs. `data-system` on the element
that holds the icon and the name sets it, as for the badge.

**Sizes.** Height (the width is five fourths of it, `ICON_BOX`):

| Size | Height | Where                                                               |
| ---- | ------ | ------------------------------------------------------------------- |
| `sm` | 12 px  | The small system badge: a card, a typeahead row, a wizard result.   |
| `md` | 16 px  | Rows, chips, filter options and chips, the `md` badge. The default. |
| `lg` | 32 px  | A home page system tile, above its name.                            |

Sixteen pixels is where the seven are told apart at 1x by shape before
colour; at 12 the nozzle, the groove and the ring still show, and below that
Nespresso, Lavazza Blue and Dolce Gusto run together. The 6 to 8 px the old
squares took is too small for any shape. In a row the icon is centred on the
name, so rows of different capsules line up.

**Never.** The system owner's logo, logotype, capsule artwork or trade dress
in its place. An icon without the system's name beside it, or as a link's only
content. An icon for a brand: Caffitaly the system gets the icon, Caffitaly
the brand its logo (see "Brand logo"). A shape redrawn by hand: change the
outline, with its source, and both drawings follow.

### Intensity scale

The source states intensity on five scales — out of 5, 9, 10, 12 and 13 —
depending on the brand. `parseIntensity()` in `lib/catalog/attributes.ts`
returns `{ value, max, fraction }`.

**The rule the component exists for:** a customer must never be able to read
"8" on two cards and conclude they are equally strong. So the component always
shows the scale's own maximum, twice — once as a count of segments and once as
text.

**Anatomy.** A segmented track and a numeral.

```
▮▮▮▮▮▮▮▮▯▯▯▯  8 от 12          ▮▮▮▮▮▮▮▮▯▯  8 от 10
```

- _Track:_ a flex row of exactly `max` segments, `gap-px`, each `flex-1 h-1.5`.
  The first `value` segments are `bg-pine-700`; the rest are `bg-line`. First
  and last segment carry `rounded-xs` on their outer corners. `aria-hidden`.
- _Track width is fixed_ per size, whatever the scale: 64 px on a card (56 px
  on a screen narrower than 360 px, where 64 px left „12 от 13“ too little room
  in a card — every card on the screen still draws the same track), 120 px
  on the product page. The filled length is therefore `value / max` of the same
  width on every product — the fraction is what is comparable, and the fraction
  is what the eye reads — while the number of segments shows which scale the
  brand used.
- _Numeral:_ `text-2xs tabular-nums text-ink-500` (card), `text-sm text-ink-900`
  (product page): "8 от 12". Always both numbers, always "от", never broken
  (`whitespace-nowrap`). On the product page the numeral may drop under the
  track where the facts table's value column is narrower than both (a 320 px
  phone).
- _Accessible text:_ `<span class="sr-only">Интензивност </span>` before the
  numeral, so it reads "Интензивност 8 от 12".

**Variants.**

- _Card:_ track 64 px, then the numeral, on one line, 16 px high.
- _Product page (facts table row "Интензивност"):_ the band word when the data
  has `strength` ("Слабо", "Средно", "Силно"), then the track at 120 px, then
  the numeral: `Силно  ▮▮▮▮▮▮▮▮▮▮▯▯  10 от 12`.

**States.**

- _No intensity in the data_ (true of about a fifth of the catalog): the
  component renders nothing. On a card the row keeps its 16 px height.
- _A value that does not parse:_ the raw text only, no track.
- _`value` greater than `max`:_ treated as unparsed.

**Filtering and sorting** use the band (`strength`: weak, medium, strong), never
the numeral.

**Phone.** Same sizes.

**Never.** The numeral without its maximum ("Интензивност 8"). A percentage, a
rescaled figure ("6,7 / 10") or stars. A track whose segment count is anything
other than the product's own `max`. A track whose width varies with the scale,
so that a 13-step track looks longer than a 5-step one. Colour that changes
with strength (no green-to-red). Sorting a listing by the raw numeral.

### Product card

`components/catalog/product-card.tsx`. The unit the whole catalog is built
from. Two engineers building it from this section must produce the same card.

**Anatomy,** top to bottom:

```
╭──────────────────────────╮
│ [−15%]          [Изчерпан]│  1  pack well, 1:1, rounded-md, no border
│         ▕▔▔▔▔▏           │
│         ▕pack▏           │     the pack stands on the well
│        ░░░░░░░░          │     with its contact shadow
╰──────────────────────────╯
  [◘ Dolce Gusto]              2  system badge        20 px
  [BIANCHI logo] · 16 бр.      3  brand · pack        40 px
  Bianchi Gusto Forte          4  name, up to 3 lines 60 px
  Espresso

  ▮▮▮▮▮▮▮▮▮▮▯▯ 10 от 12        5  intensity           16 px
  5,60 €  ~~6,60 €~~ [Добави]  6  price · control  44/40 px
  0,35 € на чаша               7  price per cup       18 px
```

On a card narrower than 13rem (a phone's two columns) the control takes the
full width under the price, as row 8 did before Phase K.

**Container.** `<article class="group relative flex h-full flex-col">`. No
border, no fill, no shadow: the well and the type carry the card (Phase K).

1. **Pack well.** `PackWell` (`components/catalog/pack-well.tsx`) with
   `lift`, in a box `aspect-square rounded-md`.
   - With a live cut-out (see "Imagery"): the pack stands in an inner box
     inset 14 % at the sides, 10 % at the top and 13 % at the foot, anchored
     to the bottom (`object-contain object-bottom`), on a well of `well`
     fading to `paper-sunken` from 60 % down, with its contact shadow as wide
     as the pack's own footprint.
   - Without one: `bg-well` and the photograph with `fill`, `object-contain`,
     no padding (the photographs carry their own margin), as before.
   - `sizes={IMAGE_SIZES.card}`; `priority` for the first row of a page (4
     cards) and `loading="lazy"` for the rest. `alt` is the image's stored alt
     text, else the product's full name ("Bianchi Gusto Forte Espresso —
     капсули за Dolce Gusto, 16 бр.").
   - No photo: the image placeholder (below) fills the well.
   - Top left, `absolute top-2 left-2`: the reduction badge, only when
     `discountPercent` and `oldPrice` are both present.
   - Top right, `absolute top-2 right-2`: the availability badge, only when
     availability is not `in_stock`.
2. **Body.** `@container flex flex-1 flex-col pt-3`, no side padding: it
   lines up with the well's edges. Rows 2 to 5 are separated by `mt-1.5`.
3. **System badge**, size `sm`. Row height 20 px, kept when there is no badge.
   Instant coffee fits no system and has no badge; the row says
   "Разтворимо кафе" in `text-2xs font-semibold text-ink-700` instead — the
   product's kind, in plain ink, with no system colour and no `data-system`,
   because it is not a compatibility claim.
4. **Brand line.** `flex h-10 items-center gap-1.5 text-2xs font-semibold
tracking-[0.06em] uppercase text-ink-500`: the brand's logo at size `card`,
   inline and allowed to shrink (see "Brand logo"; `alt` is the brand's name,
   which is printed nowhere else on the line), a `aria-hidden` "·", then the
   pack size in `shrink-0 font-normal normal-case tracking-normal`. A brand
   with no logo shows its name in the logo's place, in `font-display
font-semibold text-sm text-ink-700`, normal case. Either part may be absent;
   the row keeps 40 px, so cards with and without a logo line up.
   `BrandPackLine` in `product-card.tsx`, shared with the wizard's result.
   Nothing on the line is cut off at 320 px: a logo gives way to the pack
   size (`shrink`); a written name cannot („Excelsio“ names nothing), so there
   the pack size moves under the name when the two do not fit side by side,
   and its "·" falls outside the line's clipped box.
5. **Name.** `<h3 class="line-clamp-3 min-h-[3.75rem] text-sm font-medium
text-ink-900">` containing the one link of the card, to the product page
   (`productHref`), with `class="after:absolute after:inset-0"`. The stretched
   link makes the whole card the target. The text is the product's `title`:
   brand and line, "Bianchi Gusto Forte Espresso". It is the shop's own name
   for the product, never the supplier's wording, and it does not repeat the
   format or the pack size: the system badge above (for instant coffee, the
   words in its place) and the brand line beside it already say both.
6. **Intensity scale**, card variant. Row height 16 px, kept when absent.
7. **Price block.** `mt-auto pt-3` — pushed to the bottom so prices align
   across a row. Below 13rem of card it is a column (price, price per cup,
   then the control at full width, `gap-3`); from 13rem a row, the price on
   the left and the control on the right, aligned at their foot
   (`@[13rem]:flex-row @[13rem]:items-end @[13rem]:justify-between`).
   - Price row, `flex flex-wrap items-baseline gap-x-2`: price in `text-lg
font-semibold tabular-nums text-ink-900`.
   - Reduced: the price is `text-clay-600`, preceded by `<span
class="sr-only">Намалена цена </span>`; the old price follows in `text-sm
tabular-nums text-ink-300 line-through`, preceded by `<span
class="sr-only">Стара цена </span>`.
   - No price: `<span class="text-sm text-ink-500">Цена при запитване</span>`.
     Never "0,00 €".
   - Price per cup, directly under: `text-xs font-medium tabular-nums
text-pine-700`, the string from `toPerServingView()` — "0,35 € на чаша", or
     "≈ 0,12 € на чаша" when estimated from weight. Row height 18 px, kept when
     absent.
8. **Add-to-cart control** (`components/cart/add-to-cart-button.tsx`), in
   the price block. A `secondary` button of size `sm`, `w-full` below 13rem of
   card and its own width from 13rem: 44 px tall below `lg`, where a card is
   touched, 40 px from `lg`; `text-sm`, `relative z-10` so it sits above the
   stretched link. A 16 px cart icon, then „Добави“. The accessible name is
   always `<span class="sr-only">Добави в количката: {name}</span>`. A press
   sends a bean to the header's cart (see "Motion").
   - In the server's HTML, and for good without JavaScript, it is a link to the
     product page's `#order` (`productHref(locale, product, "#order")`), which
     offers the phone when there is no script. Once hydrated it is a `<button>` with the same
     classes, so nothing moves; a press adds one unit and the cart notice
     answers it.
   - `out_of_stock`: the control is replaced by a `secondary` link "Виж
     продукта" of the same size, so heights still match.

**States.**

- _Rest:_ no border, no shadow but the pack's contact shadow.
- _Hover and focus-within:_ the name gains `underline underline-offset-2`. On
  devices that hover, a cut-out pack rises 5 px while its shadow widens and
  softens (`.pack-lift`, 280 ms); a photograph on white does not move.
- _Focus:_ the ring is drawn on the name link and, separately, on the
  add-to-cart control. Two tab stops per card, in that order.
- _Loading:_ none. A card arrives with its page, rendered on the server; see
  "Loading".

**Equal heights.** Every row above has a fixed or minimum height and the price
block is pinned with `mt-auto`, so all cards in a grid row are the same height
and their prices and buttons line up, whatever is missing.

**Phone.** Two columns from 320 px up. At 390 px a card is about 173 px wide,
under 13rem: the control takes the full width under the price. Nothing is hidden on a phone: system, intensity and
price per cup are the reasons to shop here. The name clamps at three lines.

**Data the card needs** beyond today's `ProductCardView`: the resolved system
id, the parsed intensity, and `pricePerServing` with `servingsEstimated`.

**Never.** A description paragraph. More than one price per cup. A star, a
rating, a "bestseller" ribbon. A second link to the same product. A gold
button — twenty-four gold buttons are not an accent. A photograph on a tinted
or padded well (only a cut-out stands on the fading well). A hover zoom. A card whose height depends on which optional rows it has.

### Image placeholder

For a product with no photograph, or whose image URL is not on our own host.

**Anatomy.** Fills the well it replaces, same aspect ratio: `flex flex-col
items-center justify-center gap-2 bg-paper-sunken`.

- A line drawing of a coffee pack, 40% of the well's width, stroke 1.5 px in
  `line-strong`, inline SVG or `/placeholder-product.svg`, `aria-hidden`.
- Beneath it: `<span class="text-2xs text-ink-500">Няма снимка</span>`. Omitted
  where the well is under 96 px wide (typeahead, thumbnails).

`alt=""` — the product name is already the card's heading. It is served from
our own origin with explicit dimensions and is never `priority`.

**Never.** Another product's photograph. A brand logo standing in for a
product. A stock photograph of coffee. A broken-image icon. A blank white box,
which reads as a photograph that failed to load.

### Brand logo

`BrandLogo` in `components/catalog/brand-logo.tsx`; the files in
`public/brand-logos/`, what a page needs to draw them in `content/brand-logos.ts`,
and where each came from in `content/brand-logo-provenance.ts` (imported by
tests only, so it never reaches the browser). A brand's own logo, shown
wherever the brand is named as a brand, sized for the place.

**Why it exists, and its limit.** A logo is the brand's trademark. We show it
for one reason: to identify the genuine product the shop sells. So it is the
brand's own file, checked against the mark on the packs in our photographs,
with that check written down beside it. It comes, in this order of
preference, from the brand's own website or press kit, the site of the company
that owns or makes the brand, the brand's own social media page, or Wikimedia
Commons; a logo library or another seller's copy only as a last resort, and
only if it matches the pack exactly (none is used today). A logo published
only on a white ground may have that white made transparent, exactly and with
nothing else changed, and a file may be scaled down; both are written down in
its provenance. It
identifies a _brand_ — the maker of a coffee — and never stands for a brewing
system: a system is named by the system badge, in text, even where the system
owner is also a brand we sell (Lavazza, Caffitaly).

**Anatomy.**

```
┌───────────── box ─────────────┐
│                               │       ┌──── box ────┐
│        [ LAVAZZA ]            │       │  ▓▓▓▓▓▓▓▓▓  │  dark ground:
│                               │       │  ▓ LOLLO ▓  │  ink-900 tile,
└───────────────────────────────┘       │  ▓▓▓▓▓▓▓▓▓  │  hugging the logo
                                        └─────────────┘
```

- _Image:_ a plain `<img>` from our own origin — not `next/image`, which would
  need `dangerouslyAllowSVG` for the SVG files. `alt` is the brand's display
  name; explicit `width` and `height` in whole pixels, so the box is known
  before the file arrives; `loading="lazy"` except on the brand page.
- _Box:_ the most room a placement gives a logo, fixed per placement (below).
  In a row of tiles the box is reserved whole and the logo centred in it, so
  every tile is the same size whatever it holds (so are a filter option's and
  a typeahead brand row's boxes, so the names after them line up); inline (the
  product page, the brand page, a card's brand line, a chip) the frame hugs the
  logo.
- _Dark tile_ (`ground: "dark"`): `bg-ink-900 rounded-sm` around the logo,
  padding per box, never filling the whole box.

**Boxes.**

| Size         | Box (w × h) | Dark-tile padding (x, y) | Where                                                                          |
| ------------ | ----------- | ------------------------ | ------------------------------------------------------------------------------ |
| `tile`       | 160 × 56    | 10, 8                    | Brands index, home page brand row.                                             |
| `header`     | 240 × 80    | 14, 10                   | Above the `h1` on a brand page.                                                |
| `line`       | 120 × 40    | 6, 2                     | The product page's brand line.                                                 |
| `suggestion` | 72 × 40     | 6, 2                     | Before the name in the search dropdown's brand rows.                           |
| `card`       | 88 × 40     | 6, 2                     | The brand line of a product card and of a wizard result.                       |
| `chip`       | 72 × 24     | 3, 2                     | Before the name in a brand chip (available to order); a typeahead product row. |

Forty pixels is the height at which every logo in the catalogue can be read,
the stacked lockups included (below), so every placement whose layout can give
it gets 40: the product page, the card and the typeahead's brand row (as tall as
a product row beside it). A
chip is 36 px tall and cannot; its 24 px box shows the five stacked lockups as
their name. The dark-tile padding in the 40 px boxes is 2 px above and below
because Lollo Caffè's and Vandino's lockups need the rest of the height.

Inside a container narrower than the box (a phone tile), the logo shrinks with
`max-width: 100%` and keeps its proportions. On a card's brand line the logo
also gives way to the pack size beside it (`shrink`), so on a 320 px phone
Biancaffè's wordmark narrows instead of pushing "500 г" out of the card.

**The optical rule.** Logos are sized by area, not by one height. At a common
height a square mark (illy, Julius Meinl, the Vergnano roundel) is a speck
beside a 4:1 wordmark (Lavazza), a quarter of its ink. Each logo instead gets
the same area — `AREA_SHARE` (0.75) of the box height squared — and its height
follows from its aspect ratio:

    height = √(0.75 × boxHeight² ÷ (width ÷ height))

So a square mark is about 0.87 of the box tall and a 4:1 wordmark half that and
twice as wide. Then, in order: no taller than the box and no shorter than
`MIN_HEIGHT` (12 px); no wider than the box, which wins over the minimum; and a
PNG is never drawn larger than its own pixels. A logo on a dark tile is fitted
to the room inside the tile's padding, so tile and logo together weigh about
what a logo on paper does. `test/brand-logo.test.ts` checks the rule and runs
every logo in the catalogue through every box.

**Legibility.** Some files are lockups whose name is a thin line under an
emblem (Bianchi, Lollo Caffè, Vandino), a brushed script under a large numeral
(3 Bourbons), or a pale gold name that fades at small sizes (Este). Each such
file records a `minHeight`, judged by eye at 1x: the smallest height at which
its name can still be read. A placement whose box would draw the logo below
that shows the name in text instead. Today that is the `chip` box for those
five brands: their active-filter chips, their chips in "Налични по поръчка" and
the brand part of their typeahead product rows.

**Grounds.** Most logos are drawn for light grounds and sit on the page's own
paper or a white tile. A logo the brand publishes only in white — Lollo Caffè,
Rema Caffè — sits on what it was made for, a dark tile in `ink-900`, the darkest
neutral; Rema's black pods agree, and Lollo's packs change colour by blend, so
no single colour of theirs is the brand's ground. Vandino's only logo is gold
drawn for a dark-green pack, about 2.1:1 on white, under the 3:1 a graphic
needs, so it sits on the same tile. Este's gold is about 2.6:1 on white too,
but every letter carries a near-black shadow and "COFFEE" is near-black, which
a dark tile would swallow, so Este sits on paper. The logo's own white on `ink-900` measures
17.36:1 (see the contrast table). Self-contained marks that carry their own
fill (illy's and Julius Meinl's red squares, the Vergnano roundel) sit on paper
as they are.

**Text fallback.** A brand with no logo — none found or none usable (Eurocaf,
Molini, each with the reason recorded), or one the sync added after the file
was written — shows its display name in the same box: `font-display
font-semibold text-ink-700`, `text-lg` in a tile and `text-sm` elsewhere,
clamped to two lines; centred in a reserved box, in normal case on a card's
brand line. A row of tiles stays even, and a card's 40 px brand line keeps its
height. Where the name is already printed next to the logo, the placement
renders nothing instead (a brand page `h1`, a chip) or keeps an empty box so
names line up (a typeahead brand row).

**Where it appears.**

| Place                          | Size         | Notes                                                                                                                                                                               |
| ------------------------------ | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Brands index (`routes.brands`) | `tile`       | Grid of tiles: logo, then the name (`h2`) and the product count in text. The logo takes `alt=""` there — the name follows inside the same link — and the fallback is `aria-hidden`. |
| Brand page header              | `header`     | Logo above the `h1`, eager; the `h1` stays text. No logo: nothing.                                                                                                                  |
| Home page, brand row           | `tile`       | Logo tiles, one link each to the brand page; `alt` is the name and the count follows in `sr-only`.                                                                                  |
| Product page, brand line       | `line`       | A small logo linking to the brand page, beside the system badge; `alt` is the name, so it is the link's name. Not legible or absent: the Label-style text link.                     |
| Search typeahead, brand rows   | `suggestion` | Before the name, `alt=""` (the name follows); an empty box with no logo.                                                                                                            |
| Product card, brand line       | `card`       | Wherever a card is drawn: listings, search, brand pages, landings, related products, home shelves. In place of the name, so `alt` is the name. No logo: the name in its place.      |
| Wizard result, brand line      | `card`       | As on the product card.                                                                                                                                                             |
| Brands index, "by order" chips | `chip`       | The brands with no product in stock, as chips: before the name, `alt=""`; not legible at 24 px: the name alone.                                                                     |
| Search typeahead, product rows | `chip`       | After the system badge, `alt` the name, then "·" and the pack size. Not legible: the name in text, as before.                                                                       |
| Structured data                | —            | `logo`, as an absolute URL, on the `Brand` in the Product and brand-page JSON-LD when a logo exists.                                                                                |

**Where it does not.** Beside a brewing system's name: the system chips,
the system filter options and chips, the system badge and the brand page's
"Сравнете с останалите марки" shelves carry the system's icon, even
for Caffitaly and Lavazza, which are both (see "Never"). Breadcrumbs and
product names, where the brand is a word in a sentence-like row and the logo
is a few pixels away. Running text (the brands index introduction, a brand
summary sentence). The coffee-machine brands (`za-kafemashina`): they make
the machines a customer already owns, are not brands the shop sells, and have
no logo here. Anywhere a logo would come out smaller than it can be read, it is not
shown.

**Never.** Recolour, invert, crop, stretch, redraw, outline or trace a logo.
Combine two logos, or a logo with our own mark, or set text over one. Put a
logo on a ground it was not drawn for (a white-only logo on paper, a dark logo
on the dark tile). Upscale a PNG past its own pixels. A logo from the shop
this one mirrors, an image search's thumbnail, or a copy that does not match
the pack exactly, or one whose provenance is not recorded. A logo for a brewing system or as a compatibility
claim. A logo in place of the brand's name where a screen reader needs it. A
logo as a product's photograph.

### Announcement bar

One sentence about delivery or ordering, above the header on every storefront
page. It replaces the header's utility strip.

**Anatomy.** `<aside aria-label="Доставка и поръчка" class="on-pine bg-pine-900
text-paper">` (`components/commerce/announcement-bar.tsx`) containing a shell
row: `flex min-h-9 items-center justify-center gap-x-6 py-1.5 text-xs`,
`md:justify-between`.

- _Message_: `<p class="font-medium">`, the free-delivery sentence the product
  page also prints. The figure in it is wrapped in
  `<strong class="font-semibold text-gold-300">`: "Безплатна доставка за поръчки
  от **79,00 €**".
- _Contact_ (`md` and up): opening hours in `text-pine-200`, then the phone
  number as `<a href="tel:…" class="py-3.5 font-medium whitespace-nowrap
underline-offset-4 hover:underline">` — the padding makes it a 44 px target
  on a tablet without making the bar taller.

**Content** comes from `siteConfig.commerce` and `siteConfig.contact`. One
message. **With no free-delivery threshold configured the bar is not rendered
at all** — absent, not empty, because the bar exists to carry that promise — and
the masthead then shows the phone number on every width instead.

**States.** Static. Not dismissible, not sticky (it scrolls away; the masthead
stays). Links show the `gold-300` focus ring.

**Phone.** The message only, centred, wrapping to at most two lines. The phone
number is in the masthead ("Обадете се").

**Never.** A close button — it would move the page and need state to remember.
Rotating or scrolling messages. A countdown. Emoji. A gold or clay bar: the bar
is pine, and gold marks one figure inside it. A promise configuration does not
hold.

### Header navigation

`components/layout/site-header.tsx`. Sticky (`sticky top-0 z-40`), `bg-paper`
at 95% with backdrop blur, `border-b border-line`. Two rows inside the shell.

**Row 1 — masthead.** `flex flex-wrap items-center gap-x-4 gap-y-2 py-2
md:gap-y-3 md:py-4`. The phone's spacing is tighter than the desktop's because
of the 116 px ceiling below: two 44 px rows with 8 px above, between and below
them, plus the border, come to 113 px. (`gap-y-3 py-3` on every width, as this
section first said, comes to 125 px on a phone and could not meet it.)

- Menu button (phone only), wordmark (links home, `aria-label="{name} —
начало"`, a `min-h-11` target), then the search field taking the remaining width on `md` and up
  (`max-w-md`, pushed right) and its own full-width second line on a phone.
- Phone only, right of the wordmark: `<a href="tel:…">Обадете се</a>` in
  `text-sm font-medium text-pine-700`. Below 360 px the line has no room for
  the words beside the cart (the four come to 307 px where a 320 px phone has
  288): the link is then a 44 px square holding a 20 px handset, and the
  words are `sr-only`.
- The cart (`components/cart/cart-link.tsx`): a 44 by 44 px `ghost`-style link
  to the cart page (`routes.cart`) holding the 24 px cart icon, named
  "Количка" and, once there is something in it, ", 3 броя" (`sr-only`). The
  count is a `bg-pine-900 text-paper text-2xs font-semibold tabular-nums
rounded-xs` badge over the icon's top-right corner, `aria-hidden`, outside
  the flow; it is drawn only once the browser's cart has been read, so the
  server's HTML has none and nothing moves when it appears. After the search
  field on a wide screen; on a phone it ends the first line, beside "Обадете
  се" (`-ml-3`: 4 px apart, the icon's own box giving the rest). The cart page
  is fetched ahead on intent (a pointer over the link, a finger on it, focus),
  not for the link being on the screen: its order form brings react-hook-form
  and zod, which a page still loading must not fetch.

**Row 2 — the rail** (`md` and up). `<nav aria-label="Основна навигация">`, one
`ul`, `flex items-center gap-x-6`. Organised by what the customer owns.

| #   | Label                           | Target                                       | Notes                                                    |
| --- | ------------------------------- | -------------------------------------------- | -------------------------------------------------------- |
| 1   | Капсули ▾                       | the capsule parent listing                   | Opens the systems panel.                                 |
| 2   | Дози ESE                        | the ESE pods listing                         |                                                          |
| 3   | Кафе на зърна                   | the beans listing                            |                                                          |
| 4   | Намери по машина                | the machine finder (`routes.machines`)       | First-class, with a 16 px machine icon before the label. |
| 5   | Вендинг зона                    | its page (`routes.vending`)                  | Shown once the page exists.                              |
| —   | _(pushed right with `ml-auto`)_ |                                              |                                                          |
| 6   | Кое кафе е за вас               | the wizard (`routes.wizard`)                 |                                                          |
| 7   | Марки                           | the brands index (`routes.brands`)           |                                                          |
| 8   | Промоции                        | the promotions listing (`routes.promotions`) | `text-clay-600`. Shown only when a promotion exists.     |

Categories and systems with no products are not listed. The structure is
built once, by `buildNavigation()` in `components/layout/navigation.ts`, from
`BREWING_SYSTEMS` and the category tree; no slug is typed into the header. In
the rail and the panel a system goes by its short name ("Nespresso"), because
the group's heading supplies the noun.

- _Rail link:_ `inline-flex items-center gap-1.5 border-b-2 border-transparent
py-3 text-sm font-medium text-ink-700`.
- _Hover:_ `border-pine-500 text-ink-900`.
- _Current section:_ `border-pine-900 text-ink-900`, `aria-current="page"` (or
  `"true"` on an ancestor).

**The systems panel** (under "Капсули"). Opens on hover and on `focus-within`,
with CSS alone, so it works without JavaScript; the parent label is itself a
link, so a touch on a tablet navigates. `absolute left-0 top-full z-50 w-[34rem]
rounded-md border border-line bg-paper-raised p-2 shadow-float`, two columns:

- _Left, the systems:_ a heading in the Label style, "Капсули по система", then
  one row per capsule system that has products. Row: `flex min-h-11 items-center
gap-2.5 rounded-sm px-3 text-sm text-ink-900 hover:bg-paper-sunken`, carrying
  `data-system`: the system's 16 px icon (`aria-hidden`), the system
  name, and the product count right-aligned in the Count style. Last row: "Всички
  капсули" in `font-medium text-pine-700`.
- _Right, the way out for someone who does not know their system:_ a
  `bg-pine-100 rounded-sm p-4` block — title "Не знаете коя е вашата система?"
  (`text-sm font-semibold text-pine-900`), one line "Намерете машината си по
  марка и модел и ще ви кажем какво пасва." (`text-sm text-ink-700`), and a link
  "Намери по машина →" (`text-sm font-medium text-pine-700 underline`).

**Search field.** Existing behaviour stays: a real `GET` form to the search
page (`routes.search`), typeahead layered on top. Field per "Inputs" at `min-h-11`; the submit is a
`primary` button attached to its right edge. A typeahead product row shows a
40 px well, the name, the system badge (`sm`), the brand's logo at size `chip`
(`alt` the name; the name in text where the logo cannot be read at that size),
the pack size, and the price; a brand row shows the brand logo at size
`suggestion` (`alt=""`), then the name and the count. The server draws the
field itself and it hydrates in place; the typeahead — its requests, its panel
and everything in a row — is fetched after the page has loaded, or the moment a
pointer or the focus reaches the field (`search-suggestions.tsx`, "The Quiet
Load Rule"). Until then the field is a plain search box; from then on it is a
combobox, which names its list in `aria-controls` only while the list is in
the page. Its `<input>` is never replaced, so nothing typed is lost and a
phone's keyboard stays open while the typeahead arrives.

**Phone.** Row 2 is hidden; the menu button opens the drawer. The sticky header
is two lines — masthead and search — and must not exceed 116 px.

**Never.** Brand ahead of system in the rail. A rail that wraps to two lines at
1024 px — if it does, "Вендинг зона" moves into the drawer and footer first. A
panel that opens only on hover. A second, hidden copy of the search field. Pill
buttons or icons-in-circles for categories.

### Mobile drawer

`components/layout/mobile-nav.tsx` (the trigger) and `mobile-drawer.tsx` (the
panel). The same structure as the rail, in the same
order, with nothing left out, and with the destinations the rail has no room
for: Консумативи, Доставка и плащане, Блог, Контакти.

**Trigger.** In the masthead, left of the wordmark: a 44 by 44 px `ghost` icon
button, `aria-label="Меню"`, `aria-expanded`, `aria-controls`. Rendered as a
link to the category index (`routes.categories`) so that without JavaScript it
leads to a page with the same structure.

**Panel.** `role="dialog" aria-modal="true" aria-label="Меню на сайта"`, fixed,
left edge, `w-[86%] max-w-sm`, full height, `bg-paper`, `shadow-float`, over a
`bg-ink-900/40` scrim. It scrolls internally; the page behind does not.

Contents, top to bottom:

1. **Head.** The wordmark and a 44 px close button (`aria-label="Затвори
менюто"`), `border-b border-line`.
2. **Two entry points,** as full-width rows with a border, `min-h-14`:
   "Намери по машина" (icon, then label, then one line of `text-xs
text-ink-500`: "По марка и модел") and "Кое кафе е за вас" ("Няколко въпроса,
   три предложения").
3. **"Капсули по система"** — a Label-style heading, then one row per system,
   always expanded (no accordion): the system's icon, name, count. Then
   "Всички капсули".
4. A hairline, then plain rows: **Дози ESE** and **Кафе на зърна**, each with
   its count and only while it has products; any top-level category that
   belongs to no system, with its count; then **Вендинг зона** and
   **Консумативи**. The category rows are empty today and are there so that a
   category the sync adds is reachable the day it appears.
5. A hairline, then **Марки, Промоции** (clay, only when one exists),
   **Блог, Доставка и плащане, Контакти**. The journal is called „Блог“
   wherever a customer reads its name; „Дневник“ is not used.
6. **Foot,** `border-t border-line bg-paper-sunken p-4`: the phone number as a
   `tel:` link in `text-base font-medium text-pine-700`, and the opening hours
   in `text-sm text-ink-500`.

Row: `flex min-h-12 items-center gap-2.5 rounded-sm px-3 text-base text-ink-900
hover:bg-paper-sunken`. The current page's row is `bg-pine-100 font-medium
text-pine-900` with `aria-current="page"`.

**Behaviour.** Focus moves to the close button on open, is trapped inside, and
returns to the trigger on close. Escape, the scrim and any navigation close it.
Slides in over 200 ms. It opens on the first tap, with nothing to fetch: its
code is part of the page's own.

**Never.** A drawer whose order differs from the rail. Systems hidden behind a
second tap. A full-screen takeover that hides the page entirely. Search inside
the drawer — it is already in the header.

### Home page

`app/(site)/[lang]/page.tsx`. Sections in this order. Every section is driven by data
and is omitted entirely when it has nothing to show; no section renders an
empty shell or a placeholder message.

| #   | Section            | Ground         | What it is for                                                             |
| --- | ------------------ | -------------- | -------------------------------------------------------------------------- |
| 1   | Hero               | `pine-900`     | Say what the shop is and start the customer from their machine.            |
| 2   | Delivery promise   | `paper`        | Answer "what does delivery cost and how do I pay" before anything else.    |
| 3   | Shop by system     | `paper`        | The main way into the catalog.                                             |
| 4   | Wizard entry       | `paper-sunken` | Catch the customer who does not know their system or what they like.       |
| 5   | Promotions         | `clay-100`     | Reduced products. Only when there are any.                                 |
| 6   | New arrivals       | `paper`        | Show the shelf: real packs, real prices.                                   |
| 7   | How ordering works | `paper`        | Explain the cart and the call back, in three steps.                        |
| 8   | Brands             | `paper`        | A route in for the customer who shops by brand.                            |
| 9   | Journal            | `paper-sunken` | Latest articles. Only when there are any.                                  |
| 10  | Vending Zone       | `espresso-900` | Send the business buyer to the page written for them. Only when it exists. |

**1. Hero.** `<section class="hero-lit on-pine relative isolate overflow-hidden
bg-pine-900 text-paper">`, shell, `grid gap-8 py-10 md:grid-cols-12
md:items-center md:py-16`. `.hero-lit` draws warm light falling on the green
from the right and a fine grain over it, in CSS (`globals.css`).

- _Text, `md:col-span-6`:_
  - Eyebrow, Label style in `text-gold-300`: "{brands} марки · {products}
    продукта", both counted from the database.
  - `h1`, Hero title: the shop's tagline, its last words
    (`siteConfig.taglineAccent`, „с грижа“) in the italic accent
    (`font-accent font-medium italic text-gold-300`; see "Typography").
  - Lead in `text-pine-200`, max 48ch: one sentence on what is sold and how
    ordering works.
  - Actions, `mt-6 flex flex-wrap gap-3`: an `accent` button, size `lg`,
    "Намерете кафе за вашата машина" → the wizard; then the on-pine secondary
    button, "Разгледайте по система" → the tiles (`#systems`).
  - Under them, `mt-4 text-sm text-pine-200`: "Не знаете каква система е
    машината ви? " and a `text-gold-300 underline` link "Намерете я по марка и
    модел" → the machine finder.
- _Still life, `md:col-span-6`,_ while at least three packs have live
  cut-outs (`selectHeroStillLife` in `lib/catalog/home-shelf.ts`): up to four
  packs, chosen by the shelf's rule below, standing together on a square stage
  with no surface and no straight edge — a soft pool of shade (`.hero-floor`)
  grounds them. Places go by shape: the most upright pack in the centre, the
  widest in front on the right, the next most upright behind on the left, the
  last in front on the left, each turned a few degrees, its width from its own
  proportions, with a contact shadow at its foot. Seven drawn beans lie round
  their feet and a glass of espresso steams on the right (see "Imagery").
  Each pack is a link to its product, `alt` the product name. The centre pack
  is the one preloaded image (`fetchPriority="high"`); the rest are lazy.
  - _Arrival,_ once, in CSS: each pack is set down (18 px, 0.8 s, staggered
    80 ms), its shadow spreads, the glass follows, the beans drop. The centre
    pack moves without fading ("The Still LCP Rule"); title and lead never
    move. The steam loops while on screen.
  - _Phone:_ under the text, a square stage up to 440 px wide.
- _Shelf, `md:col-span-6`,_ while fewer than three cut-outs are live: six real
  packshots in a `grid grid-cols-3 gap-3`.
  Each is a link to its product: a `aspect-square rounded-md bg-well` well with
  the image `object-contain`, `alt` the product name. Selection is
  deterministic and from data — the newest product with a photograph in each
  system, in `BREWING_SYSTEMS` order, the first six — never a hand-typed list.
  The first image is `priority`; `sizes="(min-width: 768px) 16vw, 30vw"`.
  Fewer than three products with photographs: the shelf is omitted and the text
  spans the row.
- _Phone:_ text first, then the first three wells in one row; the other three
  are not rendered. Buttons are full width and stacked.

**2. Delivery promise.** A `border-b border-line` strip, `py-5`. Up to four
facts in a `grid grid-cols-2 gap-4 md:grid-cols-4`: delivery (fee and
free-delivery threshold), delivery time, payment methods, and "Потвърждаваме по
телефона". Each: a 20 px icon in `text-pine-700`, a title in `text-sm
font-semibold text-ink-900`, one line in `text-xs text-ink-500`. Each fact
comes from `siteConfig.commerce` and is omitted when unset. Fewer than two
facts: the strip is omitted.

**3. Shop by system.** `id="systems"`. `SectionHeading`: "Изберете по машината
си", description "Всяка система приема само своите капсули." Then the tile
grid: one tile per system with products, in `BREWING_SYSTEMS` order, and a last
tile that is the machine finder.

- _System tile:_ `<a data-system={id} class="group reveal-on-scroll flex
h-full flex-col rounded-md bg-(--system-wash) p-4 transition-colors">`. No
  border and no coloured rule: the wash is the tile. Tiles rise into place as
  the row scrolls into view (see "Motion").
  - The system's capsule at 40 px (`tile-capsule`), `mb-3`, above the name; on
    hover it tips out of the tile, 10°.
  - Name: Panel title, `text-ink-900`, underlined on hover.
  - `summary` from `BREWING_SYSTEMS`: `mt-1 line-clamp-2 text-sm text-ink-700`.
  - Foot, `mt-auto pt-4 flex items-center justify-between`: "{n} продукта" in
    `text-xs font-semibold tabular-nums text-(--system)`, and "→"
    (`aria-hidden`).
- _Finder tile:_ `bg-espresso-900 text-paper` (inside `.on-espresso`), same
  shape, title "Не знаете системата?", line "Намерете машината си по марка и
  модел." in `text-espresso-200`, foot "Намери по машина →" in
  `text-gold-300`. Always shown, always last.
- _Phone:_ two columns; the summary clamps to two lines.

**4. Wizard entry.** A band, `bg-paper-sunken`. Inside the shell, one
`bg-gold-100 rounded-md p-6 md:p-8` panel, `md:grid
md:grid-cols-[1fr_auto_auto] md:gap-10`. Left: Section title "Кое кафе е за
вас?", a paragraph ("Няколко въпроса и три предложения — с причините за
всяко."), and a `primary` button "Започнете" → the wizard. Middle: the crema
drawing, 144 px, rising in with the scroll (see "Imagery"). Right: the wizard's
step labels (`STEP_LABELS`) as a numbered list, each numeral in a 24 px
`bg-gold-500 text-ink-900 rounded-xs` square. On a phone the drawing and the
list are hidden.

**5. Promotions.** `bg-clay-100`, `border-y border-line`. `SectionHeading`
"Намалени в момента" with a `secondary` `sm` action "Всички промоции". Four
cards (`priorityCount={0}`); three from `md` to `lg`, where the grid has three
columns and a fourth would sit alone on a row.

**6. New arrivals.** `SectionHeading` "Ново в асортимента", action "Всичко".
Eight cards; on a phone, four; from `md` to `lg`, six, so the three-column
grid ends on a full row. None is `priority` — the hero holds the LCP
element.

**7. How ordering works.** `SectionHeading` "Поръчката е на една стъпка". Three
steps, no boxes: each a 56 px `rounded-md bg-paper-raised` square holding its
24 px line icon in `text-pine-700` (cart, form, phone), its 24 px
`bg-gold-500 text-ink-900 rounded-xs` numeral on the square's corner, and one
sentence in `text-base text-ink-900` — beside the square on a phone, under it
from `md` (`md:grid-cols-3`, centred). From `md` the curl from the mark joins
the three squares (`gold-600`, 2.5 px) and draws itself as it scrolls from
the middle of the screen to a third of the way down (`draw-on-scroll`; see
"Motion"), where a reader is looking. The sentences are „Сложете в
количката кафето, което искате.“, „Оставете име, телефон и къде да
доставим.“ and „Звъним ви, за да потвърдим и да уговорим доставката.“ Under the grid, in
`text-sm text-ink-500`: "Без регистрация и без плащане на сайта. Предпочитате
да говорим?" and the phone number as a `text-pine-700 underline` link.

**8. Brands.** `SectionHeading` "Марките, които предлагаме", action "Всички
марки". An open wall of logos: from `md` a `grid-cols-4` grid,
`lg:grid-cols-6`, with no box round each cell — only hairlines between them
(`gap-px`, each cell `bg-paper` with a 1 px `ring-line`, the outer rings
clipped, so a short last row ends open).
Each cell is a link, at least 80 px tall, holding the brand logo at size
`tile` (see "Brand logo") — or, with no logo, the name in the same cell — and
the product count in `sr-only`; hover lifts the cell to `paper-raised`. On a
phone one scrolling row.

**9. Journal.** `SectionHeading` "От блога". Up to three article cards, a
tone step and no border (`bg-paper-raised` on the sunken band): the article's
drawing, 80 px tall (`ArticleDrawing`, chosen by its subject; see "Imagery"),
the date (Meta), the title (Panel title, underlined on hover), a one-line
summary.

**10. Vending Zone.** `on-espresso bg-espresso-900 text-paper`, one row:
Section title, one sentence in `text-espresso-200`, the `on-espresso` button.
On espresso so the page does not close on the green it opened with. No `accent`
button here; the hero has the page's gold. It is the page's last section and
carries `data-ends-on-band`, so the newsletter band meets it edge to edge (see
"The frame's foot").

**Never.** A carousel or slider. A photograph of beans, cups or people (beans and
cups are drawn; see "Imagery"). A
"featured" or "bestseller" row chosen by hand. Review or trust-badge strips. A
section that shows a heading over nothing. A second gold button below the hero
within the same viewport as the first.

### Listing page

Category, brand, promotions and search share `CatalogListing`.

**Page head,** inside the shell:

1. Breadcrumbs, by format and never by brand, with no „Категории“ step in
   between: Начало › Кафе капсули › Капсули за Dolce Gusto. Each step is named
   as the page it leads to names itself. A brand page's trail is Начало ›
   Марки кафе › the brand.
2. `h1`, Page title. On a system's listing the system badge (`md`) sits above
   it. The `h1` is the listing's own heading from `content/category-copy.ts`
   ("Капсули за Dolce Gusto", "Капсули, съвместими с Nespresso"), which says
   „за“ or „съвместими с“ a system wherever the capsules are made by others.
3. The category's stored description, `text-base text-ink-700`, max 68ch.
   Omitted when empty.
4. On a system's listing, one line, `text-base text-ink-700`: for a capsule
   system "Става за машини {system}. ", for pods and beans the system's own
   summary; then the listing's one link to the machine finder, "Не знаете
   системата? Намерете машината си" (`font-medium text-pine-700 underline`).
   It is the only link from a listing back to the machine finder.
5. On a parent listing ("Кафе капсули"): a row of choice chips, one per
   subcategory with products, systems first in `BREWING_SYSTEMS` order. Each
   carries `data-system`, the system's icon, **the listing's own name**
   ("Капсули за Dolce Gusto", not "Dolce Gusto") and its count. The name is
   the one a breadcrumb or a footer link gives that listing, so a system's
   icon never stands beside a bare trade name and one destination has one
   anchor.
6. Related pages (`RelatedLandings`), when the page has any: a `nav` of text
   links in `text-sm`, `font-medium text-pine-700 underline`, each a 44 px row
   below `lg`. A link with a note takes a line of its own, the note after it
   in `text-ink-500` — below `lg` on the line under the link, rather than
   wrapping beside a row that tall; links without one share a line. A system's shelf links the decaf and
   cheapest-per-cup listings here.

The written introduction is not in the head. It sits **below** the listing, on
the first page only: an `h2` in the Section title style, two or three
paragraphs in `text-base text-ink-500` (max 65ch) in which a phrase that names
another listing is a link to it, then a row of text links: at most one journal
article, and "Помощник за избор на кафе" → the wizard. Products stay first.

A brand page's head is its own: the brand's logo (`header` size), the `h1`,
the brand's tagline and description where the record has them, one generated
sentence on what the brand is stocked in, a row of choice chips "Сравнете с
останалите марки:" linking to each system's listing by the listing's own name,
then the related pages. A shelf the related pages already link is left out of
the chips.

The four landing listings (`app/(site)/[lang]/_components/landing-page.tsx`)
use the same card and grid with no filter rail, toolbar or pagination:
breadcrumbs (Начало › the page), `h1`, a short introduction, a row of chips
that jump to each system's section when there is more than one (each with the
system's icon, name and count), the related pages, then one section per
brewing system — an `h2`, one sentence and its grid, cheapest per cup first.

**Body.** `lg:grid lg:grid-cols-[240px_1fr] lg:gap-8`.

**Filter rail** (`lg` and up). `sticky top-[header height + 16px]`,
`max-h-[calc(100dvh-…)] overflow-y-auto scrollbar-quiet`. The rail is the only
scroll container; nothing inside it scrolls (the phone sheet follows the same
rule). `FilterPanel`:

- Head: "Филтри" in the Label style; when filters are active, a link "Изчисти
  всички (n)" in `text-xs text-pine-700 underline`.
- Groups, in this order, each a `<details open>` with a `summary` in `text-sm
font-semibold text-ink-900` and a chevron that rotates when open:
  1. **Система** — on listings that mix systems (search, brand, promotions,
     "Капсули"). Each option carries `data-system` and shows the system's
     16 px icon before the name.
  2. **Марка** — hidden on a brand page. Any group of 11 or more options
     shows its first 8 (most products first) and folds the rest into a
     `<details>` whose summary reads "Покажи още {n}" / "Покажи по-малко" in
     `text-sm text-pine-700`; it renders open when a folded option is
     selected. Never an inner scroll box: it drew a second scrollbar beside
     the rail's. Each option shows the brand's logo at size
     `facet` (`alt=""`, the name follows) between the checkbox and the name;
     a brand with no logo keeps the empty box, so the names line up. The row
     is the box's 40 px from `lg` (`lg:min-h-10`), and 44 px below it like
     every other option.
  3. **Интензивност** — the three bands: Слабо, Средно, Силно. Never numerals.
  4. **Кофеин** — С кофеин, Без кофеин.
  5. **Ароматизирано.**
- An option is a link (works without JavaScript), `flex min-h-11 items-center
gap-2.5 rounded-sm px-1 text-sm hover:bg-paper-sunken lg:min-h-9`: the 18 px
  checkbox,
  the label (`text-ink-700`; `font-medium text-ink-900` when checked), the
  count in the Count style. `aria-pressed` reflects the state.
- An option with no matching products is not rendered. A group with no options
  is not rendered.

**Toolbar,** above the grid: `mb-4 flex flex-wrap items-center justify-between
gap-3`.

- Left: "**{n}** продукта" — the number in `font-medium text-ink-900`, the word
  in `text-sm text-ink-500`; `aria-live="polite"`.
- Right: the "Филтри" button (below `lg`; `secondary`, `min-h-11`, a filter
  icon, and the active count in a `bg-pine-900 text-paper rounded-xs px-1.5
text-2xs` box), then the sort control.
- Sort: a visible label "Подреди:" (`text-sm text-ink-500`, hidden below `sm`
  where it becomes `sr-only`) and a native `select`, `min-h-11` below `lg` and
  `min-h-10` from it, inside a `GET` form with a submit button in
  `<noscript>`. Options, in order: Най-подходящи;
  Цена на чаша: ниска към висока; Цена: ниска към висока; Цена: висока към
  ниска; Първо най-новите; Име А–Я; Име Я–А.
  When sorted by price per cup, products with no per-cup figure come last.

**Active filters.** Directly under the toolbar: `<ul aria-label="Активни
филтри" class="mb-4 flex flex-wrap items-center gap-2">` of active-filter
chips, in the order of the groups above, ending in a text link "Изчисти
всички". Not rendered when no filter is active. A system chip carries the
system's icon; a brand chip carries the brand's logo at size `chip` (`alt=""`)
before its name, or the name alone where there is no logo or it cannot be read
at that size.

**Grid.** `ProductGrid`: 2 columns, 3 from `md`. The first four cards are
`priority`.

**Pagination.** The `Pagination` primitive: real links, `rel="prev"` and
`rel="next"`, the current page `bg-pine-900 text-paper` with
`aria-current="page"`. Items are `min-h-11 min-w-11` below `lg`, `min-h-10
min-w-10` from it; the row wraps rather than widen a narrow page.

**Indexing.** Filtered, sorted and paginated URLs are `noindex` with the
canonical on the clean first page. New parameters (system, sort by price per
cup) join the same rule.

**Phone.**

- No rail. The baseline is a `<details>` disclosure titled "Филтри" above the
  grid, containing the same `FilterPanel` — this is what works without
  JavaScript.
- With JavaScript the "Филтри" button opens a bottom sheet instead:
  `role="dialog" aria-modal="true"`, `max-h-[85dvh] overflow-y-auto
rounded-t-lg bg-paper p-5 shadow-float`, over the scrim. Head: "Филтри"
  (Panel title) and a 44 px close button. Foot, `sticky bottom-0`: a `primary`
  `lg` full-width button "Покажи {n} продукта". Focus is trapped and returns to
  the trigger; Escape and the scrim close it.
- Toolbar, below `sm`: the count and "Филтри" share the first line, the button
  pushed right; the sort select has the second line to itself, full width. A
  native select shows its chosen option clipped to its own width, and at half
  of a 320 px screen „Най-подходящи“ was cut off. From `sm`: the count on the
  first line, "Филтри" and the sort control sharing the second.
- The grid stays two columns.

**States.**

- _No products match the filters:_ the empty state, title "Няма продукти с тези
  филтри", description "Махнете някой филтър и опитайте пак.", action "Изчисти
  филтрите" (`primary`). The toolbar, chips and rail stay.
- _Empty category:_ title "Тук още няма продукти", action "Кое кафе е за вас" →
  the wizard.
- _Search with no results:_ title "Не намерихме „{term}“", description
  "Проверете изписването или опитайте с марка или система.", actions: the
  search field, and "Намери по машина".
- _Loading:_ none. A listing renders whole on the server, and a filter or a
  sort is a navigation to another such page; see "Loading".

**Never.** Filtering in the browser by hiding nodes. A filter that needs
JavaScript. An intensity filter by numeral. A price slider. Infinite scroll. A
filter option that leads to zero results. A sticky toolbar on a phone — the
header already holds 116 px.

### Product page

`app/(site)/[lang]/[slug]/_components/product-page.tsx`, reached through
`[lang]/[slug]/page.tsx`. Order on the page is the order a customer decides in:
does it fit, what does it cost, how do I get it, then the details.

**Breadcrumbs** follow the format, not the brand: Начало › Кафе капсули ›
Капсули за Dolce Gusto › the product's title. The system's step is named as
its listing is. The brand is linked above the heading and in the facts table
instead. A category that backs a business section is that section's page,
named as the page is: an instant coffee filed under the source's vending
section reads Начало › Кафе за вендинг машини › the product's title.

**Top,** `grid gap-8 lg:grid-cols-2 lg:gap-12`, under the breadcrumbs.

**Left — gallery** (`lg:sticky lg:top-[header height + 16px] lg:self-start`).

- Main well: `relative aspect-square rounded-md border border-line bg-well`,
  image `object-contain`, `priority` (it is the LCP element),
  `sizes="(min-width: 1024px) 560px, 100vw"`.
- Thumbnails, when there is more than one image: a row of 64 px `rounded-sm
border border-line bg-well` buttons, `gap-2`, under the well. Selected:
  `border-2 border-pine-700`, `aria-current="true"`. Each has `aria-label="Снимка
{i} от {n}"`.
- Phone: the images are a horizontal `snap-x snap-mandatory` scroller of
  full-width wells with a counter "1 / 3" (`text-xs text-ink-500`) beneath. No
  thumbnails.
- No image: the image placeholder in the same well.

**Right — summary,** in this order:

1. System badge, `md`, linking to the system's listing; then the brand: its
   logo at size `line`, linking to the brand page (see "Brand logo"), or, with
   no logo legible at that size, the name as a Label-style link in
   `text-pine-700`.
2. The name, in two parts. Both are the shop's own wording, computed from the
   record; the supplier's name for the product is never shown to a customer.
   - `h1`, Page title: brand and line — "Borbone Crema Classica".
   - Directly under it, `mt-1 text-base text-ink-700 tabular-nums md:text-lg`:
     the format and quantity line — "Капсули за Dolce Gusto, 16 бр.". Text,
     not a badge: it is the second half of the name. Omitted when neither the
     format nor the pack size is known.
3. Badge row, `mt-3 flex flex-wrap gap-2`: availability; and the pack size
   (`neutral`) only when the line above could not say it.
4. For a capsule or pod, the compatibility line, `mt-3 text-sm text-ink-700`:
   "Става за машини {system}. " and a link "Проверете вашата машина" → the
   machine finder. Wording is "става за" or "съвместими с", never
   "оригинални". Instant coffee has no system: no badge in row 1, no line
   here, no "Става за тези машини" section, and nothing in their place — the
   line under the `h1` ("Разтворимо кафе, 200 г") already says what it is.
5. Price block, `mt-5`:
   - Price: `text-3xl font-semibold tabular-nums text-ink-900` (Inter).
     Reduced: `text-clay-600`, followed by the old price in `text-lg
tabular-nums text-ink-300 line-through` and the reduction badge; the same
     `sr-only` prefixes as on the card.
   - Under the shop's own promotion, and only when there is a reduction to
     show, `mt-3 text-sm text-ink-700` below the price per cup: the
     promotion's customer name in `font-semibold text-ink-900` if it has one,
     and "Намалението важи до 15 ноември."; then, `mt-1 text-xs text-ink-500`,
     that the struck price is the lowest of the last 30 days before the
     reduction. No countdown. A promotion with nothing to claim shows the
     price alone (`product-price.tsx`).
   - Directly under, `mt-1 flex flex-wrap gap-x-4 text-sm font-medium
tabular-nums text-pine-700`: the price per cup ("0,35 € на чаша", or
     "≈ …" when estimated) and, for goods sold by weight, the unit price
     ("39,80 € / кг").
   - No price: "Цена при запитване — обадете ни се и ще ви я кажем." in
     `text-lg text-ink-500`.
6. Short description, `mt-4 text-base text-ink-700`, max 60ch. Omitted when
   empty.
7. **Order panel,** `mt-6`, `id="order"` (below).

**Order panel.** One `rounded-md border border-line bg-paper-raised` panel
holding the order controls and, under them, the delivery-and-payment block.

- The controls on top (`p-5 sm:p-6`); the block underneath, across the panel
  (`border-t border-line bg-paper-sunken p-5 sm:p-6`), its rows one under
  another, two to a row only where the panel is 42rem wide or more. Beside the controls, in a 13rem column, those sentences once
  wrapped into a tall strip and left the controls' side half empty.
- _Order_ (`AddToCartPanel`): title "Поръчайте" (`font-display text-base
font-semibold`); one sentence, `text-sm text-ink-500`; "Количество" and the
  quantity stepper (see "Cart"); the page's one `accent` button, size `lg`,
  a 20 px cart icon and "Добави в количката", and a `primary` button, size
  `lg`, "Поръчай" — side by side from `sm` (`grid sm:grid-cols-2 gap-3`), one
  under the other on a phone — which puts the product in the cart
  unless it is there already and opens the cart's order form; under both a line
  that keeps its `min-h-6` whether or not it says "В количката: 2 бр." and links
  "Към количката". Without JavaScript the whole block is `noscript:hidden`
  (`@media (scripting: none)`): a cart in the browser cannot work then, and a
  sentence saying so, with the phone as a `PHONE_LINK`, is the panel.
- _Delivery-and-payment block:_ a `dl`, `text-sm leading-relaxed`: in the
  order panel `grid gap-x-8 gap-y-5 @2xl:grid-cols-2` (`layout="grid"`, a
  container query on the block), in the cart `space-y-5`. Rows, each with a
  16 px icon in `text-pine-700`, a `dt` in `font-semibold text-ink-900` and a
  `dd` in `text-ink-700`: **Доставка** (fee and free-delivery threshold),
  **Срок**, **Плащане**, **Връщане**. Values come from `siteConfig.commerce`; a
  row with no value is omitted; if none has a value the block is omitted and
  the form takes the full width. Ends with a link "Доставка и плащане" →
  its page, `text-sm text-pine-700 underline`.
- _Success:_ the form is replaced by a `role="status"` panel, `bg-pine-100
border border-pine-500 rounded-md p-5`: title "Заявката е получена" (Panel
  title, `text-pine-900`), the server's message in `text-sm text-ink-700`. The
  delivery block stays.
- _Error:_ the field error under the field; a form-level error in the result
  line as `text-sm text-critical`. Pressing the button with the phone empty or
  wrong shows the error there before anything is sent, with focus in the field;
  an error in the optional fields opens the disclosure (Inputs, "Validation").
- _Out of stock:_ both the cart block and the form are replaced by a
  `caution` notice "В момента е изчерпан. Обадете ни се и ще ви кажем кога ще
  го има." with the phone number.
- _Product no longer sold:_ the whole panel is replaced by a `caution-100`
  notice: title "Този продукт вече не се предлага", one sentence, a `primary`
  button to the category and the phone number. The page keeps its URL and is
  `noindex`.

**Below the top grid,** each a section with `mt-12 md:mt-16`:

**Facts table.** `h2` "Характеристики". A `dl` in a `rounded-md border
border-line bg-paper-raised` panel; each row `grid grid-cols-[40%_1fr] gap-4
px-4 py-3 text-sm`, rows divided by `border-t border-line`. `dt` in
`text-ink-500`; `dd` in `font-medium text-ink-900`, left-aligned. From `lg` the
panel is `max-w-2xl`.

Rows, in this fixed order; a row whose value the record does not hold is
omitted — no dash, no "—", no "няма данни":

| Row              | Value                                                                                                                                                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Система          | The system badge (`md`), linked.                                                                                                                                                                                                           |
| Интензивност     | The intensity scale, product-page variant.                                                                                                                                                                                                 |
| Състав           | "{n}% арабика, {m}% робуста" — only from `arabica_percent`.                                                                                                                                                                                |
| Произход         | `origin`.                                                                                                                                                                                                                                  |
| Изпичане         | `roast`.                                                                                                                                                                                                                                   |
| Кофеин           | "С кофеин" or "Без кофеин".                                                                                                                                                                                                                |
| Ароматизирано    | "Да" or "Не".                                                                                                                                                                                                                              |
| Опаковка         | Weight or piece count: "1 кг", "16 бр.".                                                                                                                                                                                                   |
| Цена на чаша     | As above. When estimated, a second line in `text-xs text-ink-500` stating the dose: "Изчислено при 7 г кафе на чаша.", or for instant coffee "Изчислено при 2 г разтворимо кафе на чаша." (`GRAMS_PER_SERVING[kind]`, `servingAssumption`) |
| Цена за килограм | The unit price, for goods sold by weight.                                                                                                                                                                                                  |
| Код              | The product code.                                                                                                                                                                                                                          |
| Категория        | Linked category names.                                                                                                                                                                                                                     |

**Compatibility** (capsules and pods). `h2` "Става за тези машини". The
system's `recognise` sentence in `text-base text-ink-700`, then up to twelve
machine models from the machine database as choice chips linking to their
machine pages, then "Всички машини {system}" → the system's machine list.
Where a model is `crossFormat`, the page says so in one sentence.

**Description.** `h2` "За това кафе", then `.rich-text`, max 68ch.

**Related.** `SectionHeading` "Може да ви хареса и" — four cards from the same
system. Never a product from an incompatible system.

**Phone.** One column: gallery, then the summary. Inside the order panel the
delivery-and-payment block comes **first** (`border-b`, not `border-l`), above
the phone field, so delivery cost and payment are read before the form and
without scrolling past it. The facts table keeps two columns at 40% / 60%.

**Never.** A sticky buy bar. Tabs that
hide the facts. A fact row filled with a guess. A rating. Related products from
another system. A second `accent` button.

### Cart

The cart gathers an order; the phone call confirms it. There is no checkout,
no address and no payment (`PRODUCT.md`). The cart is in the browser
(`lib/cart/store.ts`, `localStorage`): product ids and quantities, nothing
else. Every name and price on the cart page comes from the server
(`/api/cart`), and the order is priced again when it is stored.

**Quantity stepper** (`components/cart/quantity-stepper.tsx`). One
`rounded-sm border border-line-strong bg-paper-raised` group: a 44 px square
"−" button (`lg:` 40 px), a `w-12` number field in `text-input tabular-nums`,
centred, with its own spin buttons hidden, and a "+" button. The buttons are
named "Един брой по-малко" / "Един брой повече" and are disabled at 1 and 99.
What is typed becomes the quantity on blur or Enter, brought within 1 to 99;
an empty field changes nothing.

**Cart notice** (`components/cart/cart-notice.tsx`). One per page, in the
frame, answering every add. A `role="status"` region, always present and
polite, fixed to the foot of the screen (`z-50`, `p-4`; from `md` on the right,
`md:p-6`); inside it, once something is added, a `max-w-sm rounded-md border
border-line bg-paper-raised p-4 shadow-float` panel: "Добавено в количката"
in `text-sm font-semibold`, the product's name (with "2 × " when more than
one) in `text-sm text-ink-700`, a 44 px close button, and a `primary` `sm`
link "Към количката", full width. It never takes focus. It goes after six
seconds, unless the pointer or focus is in it, and on Escape or its close
button. A full cart (50 different products) says "Количката е пълна" instead.
It is the answer to the customer's own press, which is why it is allowed where
a pop-up is not.

**Cart page** (`app/(site)/[lang]/kolichka/`, `routes.cart`, `noindex`, not in
the sitemap). Breadcrumbs, the `h1` "Количка", then:

- From `lg`, `grid lg:grid-cols-[1fr_26rem] xl:grid-cols-[1fr_28rem] lg:gap-10`
  (at 22rem the order form's paired fields were cramped): the lines on the
  left, the sum and the form on the right (`lg:sticky lg:top-44`). On a phone
  the same order, stacked.
- _Lines:_ one `rounded-md border border-line bg-paper-raised` list, rows
  divided by `divide-line`, `p-4`. A row: a 64 px `PackWell` (`sm:` 80 px,
  `rounded-sm`; the pack standing where a cut-out is live), then the
  title as a link (`text-sm font-medium`, `sm:text-base`), the detail line in
  `text-sm text-ink-500`, the availability badge when it is not "В
  наличност", the unit price "5,60 € за брой" — when the shop's own promotion
  reduces it, the price in `font-medium text-clay-600` with the struck price,
  the badge and "Промоция до 15 ноември" (or the promotion's customer name and
  "до 15 ноември") — and the price per cup in
  `text-xs font-medium text-pine-700`, then the stepper and the line total
  (`text-base font-semibold tabular-nums`) on one row, and a `ghost` `sm`
  "Премахни" with a 16 px ×.
- _A line that cannot be ordered_ (withdrawn, gone from the catalog, or out of
  stock today) keeps its row with the reason in `text-sm text-caution` — "Вече
  не го предлагаме…", "В момента е изчерпан…", "…и няма да влезе в
  заявката." — and only "Премахни". Under the list a `bg-caution-100
text-caution` line counts them. They are left out of the sum and the order.
- _Sum:_ a `rounded-md border border-line bg-paper-raised` panel: "Сума на
  продуктите (3 бр.)" and the figure in `text-xl font-semibold tabular-nums`;
  when the shop's own promotions reduce lines, a `text-sm` row "Спестявате"
  in `text-ink-700` with the figure in `font-semibold text-clay-600` (the
  source's own struck prices never count here);
  when some lines have no price, "Без 1 продукт с цена при запитване — цената
  ще ви кажем по телефона." in `text-xs text-ink-500`; then "Доставката и
  крайната сума потвърждаваме по телефона. На сайта нищо не се плаща." Under a
  `border-t`, the delivery-and-payment block with the `order` basis, which
  measures the free-delivery threshold against the sum.
- _Order form_ (`CartOrderForm`): its own panel, `p-4 sm:p-5`; `h2`
  "Изпратете заявката" and one sentence; then, all required (a red `*` after
  the label): "Име" and "Фамилия" side by side from `sm`
  (`autocomplete` `given-name`, `family-name`); "Телефонен номер"; a fieldset
  "Доставка" with two radios, "До адрес" and "До офис или автомат"; a fieldset
  "Куриер" whose radios follow the choice (Еконт and Спиди for an address, BOX
  NOW added for an office or locker; a courier the new choice does not offer is
  cleared); for an address "Пощенски код" (`9rem`, `inputMode="numeric"`) beside
  "Населено място", then "Адрес" (`street-address`); for an office "Населено
  място", then "Офис" or "Автомат BOX NOW" with a helper line. Every input is
  the `lg` field (`min-h-12`) and every radio row `min-h-11`. Then the page's one
  `accent` button "Изпрати заявката", the optional disclosure (email with "Ако
  го напишете, ще ви изпратим потвърждение със заявката.", the newsletter
  consent, the note), the result line, and the privacy sentence.
- _Sent:_ the page becomes a `role="status"` panel, `bg-pine-100 border
border-pine-500 rounded-md p-5`, with the espresso glass from `sm` beside the
  words, filling once and then steaming — the shop's one celebration, and
  decoration only (see "Motion"): "Заявката е получена" (`text-pine-900`),
  "Референция: A1B2C3D4", the server's sentence about when we will call; then
  "Какво поискахте" with the lines, the phone, and a `secondary` link home.
  The cart is emptied.
- _Empty:_ `EmptyState`, with its spill: "Количката е празна", "Изберете
  кафе от каталога и го добавете тук — или ни се обадете и ще поръчаме
  заедно.", `primary` "Към каталога" and `secondary` "Намери по машина".
- _Loading_ and _failed:_ the skeleton of the lines (see "Loading"); if the
  server cannot be reached, a `caution-100` notice "Не успяхме да заредим
  количката", "Продуктите ви са запазени.", the phone, and a `secondary`
  "Опитайте отново".
- _Without JavaScript:_ a `<noscript>` notice on `caution-100` says the cart needs it and that the
  phone works without; the skeleton is `noscript:hidden`.

**Never.** A price read from the browser. A checkout step, an address form, a
payment method to choose. A line that disappears without saying why. A count
of what other people bought. Urgency about stock.

### Wizard

`app/(site)/[lang]/izbor-na-kafe/**`, `app/(site)/[lang]/za-kafemashina/**`,
`components/wizard/**`. Every control is a link; the
answers live in the URL. The page content sits in a `max-w-2xl` column.

- _Progress:_ an ordered list in the Label style. Done steps `text-ink-500`,
  the current step `font-semibold text-pine-900` with `aria-current="step"`,
  later steps `text-ink-300`. Steps are separated by dots; on a phone the list
  wraps, and no line starts with a dot: each step's dot hangs in the 16 px gap
  before it (`gap-x-4`, `-ml-4`) and the list clips what falls outside it, so
  the dot of a step that begins a line is cut off.
- _Question:_ `h1`, Page title; a lead in `text-base text-ink-500`.
- _Option:_ a link in an `li` that is a size container (`@container`), `flex
min-h-16 items-center gap-4 rounded-md border border-line bg-paper-raised
p-4`: the picture, when there is one, then the text. Label: Panel title.
  Detail: `mt-1 text-sm text-ink-500`. Note (a count, „36 продукта“): `text-xs
tabular-nums text-ink-500 whitespace-nowrap`, in sentence case — a count,
  not an uppercase label. It follows "The Meta Rule": under the label below
  `@md` of card, on the right of the label's first line from `@md`. Hover:
  `border-pine-500 bg-paper-sunken`. Selected: `border-pine-500 bg-pine-100`.
  An option that names a system carries its capsule's drawing before the
  label.
- _Toggle_ (an optional requirement: „Без кофеин“, „Ароматизирано (ванилия,
  лешник и подобни)“): `ToggleOptionList`, a link back to the same step with
  the requirement added or removed, `aria-pressed`, one per row (`grid gap-3
max-w-2xl`): in two columns the longer labels broke onto a second line. `flex min-h-12 items-center gap-3 rounded-md border px-4 py-3
text-base`: an 18 px check box drawn as the filters draw theirs (checked
  `border-pine-900 bg-pine-900 text-paper` with the mark), the label in
  `text-ink-900` (`font-medium text-pine-900` when on), and its note — the
  number of products it leaves — by "The Meta Rule". On: `border-pine-500
bg-pine-100`, as a selected option. The check box says it is on; there is
  no „избрано“.
- _Answers so far:_ answer chips; on a phone one scrolling row.
- _Notice:_ `rounded-md border px-4 py-3 text-sm`. Neutral: `border-line
bg-paper-sunken text-ink-700`. Caution: `border-caution bg-caution-100
text-ink-900` with the title in `font-semibold text-caution`.
- _Recommendation card:_ the product card's content laid out as a row — a 96 px
  `PackWell` (128 px from `sm`), then rank "№1" (`text-pine-700`), system badge,
  brand line (the logo at size `card`, as on the card), name, reasons, caveat ("Внимание: …" in `text-sm text-caution`),
  price with price per cup, and a button "Вижте и поръчайте" (`primary` on the
  first card, `secondary` on the others). The first card has `border-pine-500`.

- _Capsule drawings:_ `components/wizard/capsule-diagrams.tsx`, on
  `/bg/za-kafemashina`, on every machine brand page and (compact) in the
  system step's options. Our own line drawings, lid up, of each capsule's side
  profile, plus a top view for the ESE pod, whose flat paper disc is what sets
  it apart. The outlines are data in millimetres
  (`components/wizard/capsule-outlines.ts`, with the source of every figure:
  a patent, a capsule manufacturer's dimensioned drawings, retailers'
  measurements, photographs), so later icons can be derived from them. Every
  drawing is at one scale — 2.35 px per mm on the plates, 1.5 px per mm in the
  compact box that all systems share, bases on one line — so relative size is
  information. Outline `ink-700`, 1.5 px; the distinguishing part 3 px in
  `pine-700`; bands and dimension lines 1 px `ink-500`. Dimensions in `ink-700`
  (rim diameter above, height beside), view labels „отстрани" / „отгоре" in
  `ink-500`, both 11 px. A plate is at most 320 px wide, the column the pages
  give it. A dimension is printed only where it is established; the
  recognition sentence beside the drawing states the same figures.

**Never.** A reason the ranking did not use. A caveat in clay. A progress bar
that implies a fixed number of steps when the flow can skip them. A capsule
drawing traced from a manufacturer's artwork, with a logo or marking, or with
a dimension we cannot cite.

### Newsletter band

`components/layout/newsletter-band.tsx`, drawn by the frame directly above the
footer on every page that does not switch it off. It replaced the footer's
fifth column, where a 260 px column left the email field a stub that showed
„name@“ beside a large button.

**Anatomy.** `<aside aria-labelledby data-newsletter-band class="border-t
border-line bg-paper-raised">` — the shop's, not the page's, so outside
`<main>`, and a landmark so it can be reached. Inside the shell, `grid gap-6
py-10 md:py-12`; from `lg` two columns, `[minmax(0,1fr)_minmax(0,28rem)]`,
`items-center gap-16`:

- _Left:_ an `h2` in `font-display text-2xl font-semibold text-ink-900`,
  „Новите кафета по имейл“, and one sentence in `text-base text-ink-700`, max
  60ch: what is sent and how often (the frame's dictionary, `newsletter`).
- _Right:_ `NewsletterForm` (`components/forms/newsletter-form.tsx`), max
  `max-w-xl`: the email field (Inputs, `min-h-12`, `type="email"`,
  `required`, `autoComplete="email"`, a visually hidden label „Имейл адрес“),
  and a `primary` button „Абонирай ме“. Side by side from `@md` of form
  (28rem: room for a whole address and the button), stacked and each full
  width below. Under them the `aria-live` result line, then the consent line
  in `text-xs text-ink-500`, tied to the field by `aria-describedby`: „Можете
  да се отпишете по всяко време. Какво пазим и защо — в политиката за
  поверителност.“, the last words a link to the privacy page.

**Ground.** `paper-raised`, a step lighter than the page, between hairlines.
On the home page it follows the Vending Zone band (`espresso-900`): it has that
band's anatomy — heading and sentence left, the action right, stacked on a
phone — on the opposite ground, so the two read as one family without being
one thing twice, and two dark bands never stack. It is not `paper-sunken`,
which would read as part of the footer under it.

**Behaviour.** A real form posting to a server action, so it works without
JavaScript. The honeypot field, the rate limit and the stored consent are the
server's (`lib/forms/actions.ts`); the consent source stays `footer` („Формата
в долната част на сайта“ in the admin panel), which it still is. While it
sends, the button is disabled (a second click sends nothing), `aria-busy`,
and says „Изпраща се…“ at the width it had. Success replaces the form with a
`role="status"` line in `text-base text-ink-900` on `paper-raised` in a
`border-pine-500` box; an error shows under the field in `text-critical`.
With JavaScript the address is checked with `newsletterSchema` when the button
is pressed, and nothing is sent until it passes; without, the server's answer
says the same thing in the same place and keeps the address in the field
(Inputs, "Validation"). That check is not in the page's first scripts: it is
fetched as the band nears the screen, watched only after the page has loaded
("The Quiet Load Rule"), or as soon as the form is touched, and takes over
the form already drawn, so nothing on the screen moves or is redrawn, and the
field keeps what was typed, its focus and its caret. A press before then is
refused by the form itself only when the field is empty or plainly not an
address, in the schema's words and without a request; any other goes to the
server, which answers in the same place, and while it is on its way the line
under the field is empty. A refusal on the screen when the check takes over
goes the moment the field is put right, as after a press of the checked form.
If the check cannot be fetched (three tries a page, the later two only when
the field gets focus), the plain form stays. The analytics event
`newsletter_submitted` records the outcome of what reached the server.

**Where it is not.** A page renders `<NewsletterBandOff />` (a hidden
`data-newsletter-off` marker; `globals.css` hides the band with
`body:has([data-newsletter-off])`, on the server's own HTML, with no script
and nothing that moves after load):

- the unsubscribe page — whoever is on it is leaving the list;
- the contact page, the Vending Zone and the consumables page — each ends on
  an enquiry form that already asks for this, as a check box, right above
  where the band would be;
- the 404 — a visitor who followed a dead link needs a way on, not an offer.

**Never.** The signup back in a footer column. A field narrower than an
address. A pre-ticked or required consent. A pop-up or a band that follows the
visitor down the page.

### Footer

`components/layout/site-footer.tsx`. `bg-paper-sunken`, `border-t
border-line`. Two tiers inside the shell, then the company line.

**Tier 1 — who we are.** From `md` a grid `[minmax(0,1fr)_auto]`: on the left
the wordmark, one sentence (`text-sm text-ink-500`, max `max-w-md`) and the
language switcher (nothing while one locale ships); on the right the contact
details as a `dl` of two columns — Телефон, Имейл, Работно време — with the
`dt` in `text-ink-500`, the phone and email as `tel:`/`mailto:` links in
`font-medium text-pine-700`, never broken (`whitespace-nowrap`), and each row
44 px tall below `lg`. On a phone the two stack.

**Tier 2 — the links**, under a hairline. Three groups, each a `nav` named by
its heading (Label style, `font-sans`: a heading's default face is Literata):

- **Магазин**, in this order: each capsule system with products, then ESE
  pods, then beans — every one under its listing's own name ("Капсули за
  Nespresso", "Кафе дози ESE"), never the bare system name, because down here
  a link stands alone and "Капсули Nespresso" would pass a compatible capsule
  off as the system owner's; then **Безкофеиново кафе** and **Най-евтино на
  чаша**, each only while its listing has products; then Вендинг зона,
  Консумативи, Марки, and Промоции while a reduction exists.
- **Помощ:** Намери по машина, Кое кафе е за вас, Доставка и плащане,
  Контакти, Блог.
- **Правна информация:** Общи условия, Поверителност, Бисквитки.

Link: `flex min-h-11 items-center text-sm text-ink-700 hover:text-ink-900
hover:underline`, `lg:min-h-7`.

| Width       | Tier 2                                                                                                     |
| ----------- | ---------------------------------------------------------------------------------------------------------- |
| Phone       | Each group a `<details>`, closed: a 48 px row with the heading and a chevron that turns.                   |
| `md`        | `grid-cols-3`: Магазин across all three, its links in three columns; Помощ and Правна информация under it. |
| `lg` and up | `grid-cols-4`: Магазин across two, its links in two columns; Помощ; Правна информация.                     |

No link wraps from `md` up: at `lg` the shop's two columns are 216 px each
and its longest name, „Капсули за Lavazza A Modo Mio“, is about 202 px.

**The disclosure.** One `<details>` per group on every width, so a phone
opens and closes it without JavaScript and the links are in the HTML on every
width. From `md` its content is shown whatever the open state
(`md:details-content:[content-visibility:visible]`) and the `summary` — a
button that a screen reader would call "collapsed" over a visible column —
gives way to a plain `h2`. Both swaps sit behind one check,
`supports-[selector(::details-content)]`: in a browser that cannot style the
opening part of a `<details>`, the summary stays on every width, so a group is
still a disclosure that opens, never a heading over links nobody can reach.

**The company line.** Under a hairline, `text-xs text-ink-500`: the copyright
and the payment methods (as text), then the company's legal line, which takes
a line of its own from `md` (`md:basis-full`). Its parts are joined by " · ";
every part but the address is `whitespace-nowrap`, so a narrow screen breaks
the line between parts and never inside a company number, and only the
address runs on. A notice that legal details are incomplete is a `caution`
notice, not clay.

**Never.** Five columns side by side. A footer link under 44 px below `lg`. A
group a phone visitor has to scroll past to reach the next. The newsletter.

### Breadcrumbs

`Breadcrumbs` in `primitives.tsx`, the first thing under the header on every
page but the home page. `text-xs text-ink-500`, steps separated by a
`text-ink-300` "/", the current page last in `text-ink-700` with
`aria-current="page"`.

- _From `lg`:_ one line that wraps, `py-4`.
- _Below `lg`:_ one line that scrolls sideways, running to the screen's
  edges, every step a 44 px row (`min-h-11`), so each link is a target and a
  product's four-step trail does not stack three tall lines above the page.
  The current page — usually what is cut off at the right — is the `h1`
  directly below. `py-1` keeps the focus ring inside the scroller; no
  scrollbar is drawn.

### Empty state

`EmptyState` in `primitives.tsx`. `flex flex-col items-center rounded-md
bg-paper-raised px-6 py-12 text-center md:py-16`: a tone step, no border.

- The spill, 64 px tall (80 px from `md`), drawn and `aria-hidden` (see
  "Imagery"): playful exactly where the copy has to say no. A caller may pass
  another drawing when something other than "nothing here" is the point.
- Title: `h2`, Panel title. Says what is true: "Няма продукти с тези филтри".
- Description: `mt-2 max-w-sm text-sm text-ink-500`. Says what to do next.
- One action, `mt-6`; at most two.

**Never.** "Упс", a cup with a face, an apology without a next step, an empty
state with no way out.

### Loading

**There is no route-level loading state.** No `loading.tsx` exists under
`app/`, and no Suspense boundary sits above a page. A boundary above the page
lets Next send the shell before the page has decided what it is, and from then
on the page can no longer answer with a status. These pages answer 308 for a
product's previous slug, a brand's stored slug and a category's stored slug,
and 404 for what does not exist; streamed after a shell, each of those becomes
a 200 that JavaScript corrects. The pages are cached (`revalidate`) and render
whole, so there is little to wait for.

What a visitor sees while something is pending:

- _The search field._ Nothing: the server draws the field itself, a real
  `GET` form that already works, and the page hydrates it where it stands.
  Its typeahead arrives after the page has loaded and changes nothing in the
  box. On the search page the page's own field is drawn with the query in
  it; the header's, whose layout is not told the address, takes the query
  from the address once the page has hydrated. Only the part that reads the
  address sits in a Suspense boundary of its own, inside the field, and draws
  nothing. The 404 offers `SearchFieldFallback`, the same box with no script
  at all. Not a skeleton.
- _A submitting form._ The button goes to the pending state: `disabled`,
  `aria-busy`, and a label that says what is happening ("Изпраща се…"). It
  keeps its width. The result arrives in the form's `aria-live` line.
- _The cart page._ The cart is in the browser and its prices come from the
  server, so the page draws the skeleton of its lines (`aria-busy`, one
  `sr-only` „Зарежда се…“) until both are in. It is the one client-side region
  that does; see "Cart page".
- _A card's „Добави“ and the header's count._ Both are in the server's HTML
  (the control as a link, the count absent) and change in place once the
  page hydrates; the count is a badge over the icon, outside the flow.

**Skeletons.** `.skeleton` (from `globals.css`) is `paper-sunken`,
`rounded-sm`, with a 1.6 s opacity pulse that stops under reduced motion. No
component draws one today. If a client-side region ever needs one, it
reproduces the boxes of what it replaces so nothing moves when the content
arrives, the region carries `aria-busy="true"` and one `<span class="sr-only"
role="status">Зарежда се…</span>`, and it never stands in for a whole page.

**Never.** A `loading.tsx`, or a Suspense boundary above a page that can
redirect or 404. A full-page spinner. A skeleton whose boxes differ in size
from the content. Shimmer gradients sweeping across the page.

### Not found

`components/not-found-body.tsx`, returned with a real 404 status and rendered
on the server, so it is readable with JavaScript off. It is drawn in two
places: `app/global-not-found.tsx`, for every URL that names nothing, inside
the shop's frame (header, search, footer) and always in Bulgarian; and
`app/(site)/[lang]/not-found.tsx`, for a `notFound()` thrown inside a page.
Shell, `min-h-[60vh]`, centred column, `py-16`.

1. "404" — `font-display text-5xl font-semibold text-pine-500`, `aria-hidden`,
   over the faint ring a cup left on the paper (see "Imagery").
2. `h1`, Page title: "Тази страница я няма".
3. `text-base text-ink-500`, max 28rem: "Може адресът да е сгрешен или
   продуктът да е спрян."
4. The search field, `max-w-md`.
5. Actions: `primary` "Към началната страница"; `secondary` "Намери по машина".
6. `text-sm text-ink-500`: "Търсите нещо конкретно? " and a link to contact.

### Error

`app/(site)/[lang]/error.tsx`. Same layout as not found, without the numeral.

1. The spill, 64 px tall (80 px from `md`), drawn and `aria-hidden` (see
   "Imagery"): something did go over, and it is not the customer's doing.
2. `h1`: "Нещо се обърка".
3. "Не е от вас. Опитайте пак след малко или ни се обадете."
4. Actions: `primary` "Опитайте отново" (calls `reset`); `secondary` "Към
   началната страница".
5. The phone number as a `tel:` link.
6. When there is a digest: "Референция: {digest}" in `text-xs text-ink-300`.

**Never.** A stack trace, an error class name or an English message. An error
page with no phone number: the customer came to order, and the phone still
works.

### Focus and skip link

- Every interactive element shows the global ring on `:focus-visible`: 2 px
  `pine-700`, 2 px offset (8.15:1 or better on every paper tone). Inside a
  `.on-pine` container the ring is `gold-300` (8.09:1). Every `pine-900` band
  carries `.on-pine`.
- `outline: none` is not written anywhere without an equal replacement.
- `.skip-link` is the first focusable element and jumps to `main`.
- Focus order follows reading order. A dialog traps focus and returns it.

### Mail

`src/emails/`, React Email, rendered to an HTML string by `renderEmail` and
sent with a plain-text twin. Every message the shop sends is drawn in
`EmailLayout`: the order confirmation, the owner's notifications, a reply from
the panel and the newsletter. The inbound forward is the exception — a band
over a stranger's own message, in the same palette.

**Anatomy.** `paper` page; a 600 px `paper-raised` sheet with a `line` hairline,
`rounded-md` and a 4 px `pine-900` top edge; the lockup at 200 px
(`public/email-logo.png`, flattened on white so a client that darkens the
message leaves it legible); content; then, under the sheet in `text-xs
ink-500`, the shop's name, phone, address, hours and legal line — and, in a
newsletter, why the reader gets it and the link to leave, first.

**Type and colour.** Literata → Georgia for headings, the system sans for the
rest (no web font loads in mail). Sizes from the scale, 11 px floor. Only the
pairings in "Measured contrast": ink on paper tones, `pine-700` links, `paper`
on `pine-900` buttons, `pine-900` on `pine-100` and ink on `caution-100`
callouts. No gold, no clay.

**Blocks.** `Heading`, `Paragraph`, `Button` (primary pine, secondary
outlined), `Divider`, `KeyValueRows`, `OrderLines` (two columns: name with
"2 бр. × 19,90 €" under it, the line total right; the sum and what it leaves
out; a line the shop's own promotion reduced says so in ink — the customer
"вместо ~~9,95 €~~, −10%" against what the page struck, the owner "−10% ·
<their name for the promotion>, редовна 9,95 €" — and the customer's sum is
followed by "Спестявате"), `Callout`, `ImageBlock` (alt required),
`AttachmentList`, `Signature`.

**Never.** A relative URL, a `<style>` block, a colour not in `theme.ts`, an
image that carries meaning without its text, HTML from the newsletter
composer (its body is a Markdown subset, `emails/markdown.ts`, drawn by these
components). `pnpm --filter @catalog/web email:preview` renders every template
to files; `test/emails.test.ts` checks the rules above on the rendered HTML.

## Do's and Don'ts

### Do

- **Do** start from the machine: system and machine finder before brand,
  everywhere there is a choice of order.
- **Do** put the system's name on every capsule and pod, in text.
- **Do** show an intensity as "8 от 12", with a track of twelve segments.
- **Do** put the price per cup, or per kilogram, directly under the price.
- **Do** mark a figure derived from weight with "≈".
- **Do** stand a cut-out pack on its well with its contact shadow, and leave a
  pack that has no cut-out on pure white, unframed.
- **Do** keep a page's likely LCP element still: it may move, never fade.
- **Do** draw what decorates — beans, steam, cups — in the drawing tones.
- **Do** show a brand's own logo wherever the brand is named as a brand, at
  a size it can be read at, and its name in text where it cannot.
- **Do** keep one gold control per viewport, on pine, on espresso or on a white
  panel.
- **Do** keep clay for a price that went down.
- **Do** reserve the box of anything optional or late, so nothing shifts.
- **Do** write every control as a link or a form first.
- **Do** omit a section, a row or a fact that has no data.
- **Do** set every comparable figure in tabular numerals with its unit.
- **Do** add a row to the contrast table before using a new colour pairing.

### Don't

- **Don't** use gold as text on a paper tone, or the accent button on `paper`
  or `paper-sunken`.
- **Don't** use a system colour without the system's name beside it.
- **Don't** show an intensity numeral without its maximum, rescale it, or sort
  by it.
- **Don't** use clay for cautions, hovers, taglines or decoration.
- **Don't** use `critical` outside a form or a destructive action.
- **Don't** lighten text with opacity. Use the next ink step.
- **Don't** round a control or a container into a pill or a circle.
- **Don't** put a shadow on anything at rest but a pack's contact shadow, or a
  bordered panel inside a bordered panel.
- **Don't** zoom or slide anything on hover. Only a pack lifts, and only where
  there is hover.
- **Don't** add a carousel, a countdown, a pop-up or a dismissible banner.
- **Don't** use stock, lifestyle or generated photography, a photograph of
  beans or cups, a system owner's logo as the mark of a system, or another
  product's photograph as a stand-in.
- **Don't** load an animation library, animate a layout property, or start a
  loop that runs while nobody can see it.
- **Don't** use a drawing tone for text, a border or a meaning.
- **Don't** recolour, crop, stretch or combine a brand's logo, or show one
  smaller than it can be read (see "Brand logo").
- **Don't** print a rating, a review, a "bestseller" label or any fact about a
  coffee that the record does not hold.
- **Don't** show "0,00 €", "—" or "няма данни" for a missing value. Say "Цена
  при запитване", or omit the row.
- **Don't** set a sentence, a system name or a brand name in uppercase.
- **Don't** set a form field below 16 px, or any text below 11 px.
- **Don't** build a control that needs JavaScript to work.

## Budgets

**Lab numbers, not field data.** Measured with `pnpm measure:budgets` against a
local production build on a shared laptop: Pixel 7 profile, DevTools "Fast 4G"
network, 4× CPU slowdown, five cold runs per page. The field numbers arrive
through Speed Insights.

**The score a phone gets in PageSpeed Insights** is a second lens:
`pnpm measure:lighthouse`, Lighthouse with PSI's mobile defaults (a Moto G
Power, 4× CPU, simulated slow 4G), five runs a page, medians, gated at 90 for
Performance and 100 for the rest. 20 October 2026, Phase L, local production
builds of `main` before (f8c57e4) and after, the reference catalog:

| Page               | Performance | LCP (simulated) | TBT         | A11y     | Best practices | SEO |
| ------------------ | ----------- | --------------- | ----------- | -------- | -------------- | --- |
| Home               | 79 → 89     | 5.31 → 3.74 s   | 114 → 30 ms | 90 → 100 | 92 → 100       | 100 |
| Listing (a system) | 79 → 88     | 5.42 → 3.87 s   | 103 → 30 ms | 100      | 92 → 100       | 100 |
| Product page       | 80 → 89     | 5.20 → 3.72 s   | 85 → 32 ms  | 100      | 92 → 100       | 100 |

Live PSI read about two points above these local builds before the change
(home 80). Locally, Best Practices also lost points to the platform's
analytics scripts, which exist only on Vercel and now mount only there.

**19 October 2026, before Phase K** — the baseline every Phase K change is
measured against. The local catalog with its real photographs (`.storage/`),
the product the listing's first card links to.

| Page                     | Metric | Budget       | Median    | Worst  | LCP element               |
| ------------------------ | ------ | ------------ | --------- | ------ | ------------------------- |
| Home                     | LCP    | under 2.5 s  | 1.03 s    | 1.14 s | the hero's lead paragraph |
| Home                     | CLS    | under 0.1    | 0.000     | 0.000  |                           |
| Home                     | INP    | under 200 ms | 72 ms     | 96 ms  |                           |
| Listing (a system)       | LCP    | under 2.5 s  | 0.89 s    | 1.13 s | the first card's photo    |
| Listing (a system)       | CLS    | under 0.1    | 0.000     | 0.000  |                           |
| Listing (a system)       | INP    | under 200 ms | 88 ms     | 112 ms |                           |
| Product page             | LCP    | under 2.5 s  | 0.89 s    | 1.10 s | the gallery photo         |
| Product page             | CLS    | under 0.1    | 0.000     | 0.000  |                           |
| Product page             | INP    | under 200 ms | 64 ms     | 104 ms |                           |
| Every page and component | WCAG   | 2.2 AA       | see below |        |                           |

**9 October 2026,** with stand-in photos of the real size:

| Page               | Metric | Budget      | Median | Worst  | LCP element               |
| ------------------ | ------ | ----------- | ------ | ------ | ------------------------- |
| Home               | LCP    | under 2.5 s | 1.22 s | 1.82 s | the hero's lead paragraph |
| Home               | CLS    | under 0.1   | 0.000  | 0.000  |                           |
| Listing (a system) | LCP    | under 2.5 s | 1.32 s | 3.02 s | the first card's photo    |
| Listing (a system) | CLS    | under 0.1   | 0.000  | 0.000  |                           |
| Product page       | LCP    | under 2.5 s | 1.46 s | 1.76 s | the gallery photo         |
| Product page       | CLS    | under 0.1   | 0.000  | 0.000  |                           |

Every median is within budget. On 9 October the listing's worst run was not: on the
listing the photo had arrived by about 0.8 s, and paint waited behind long
main-thread tasks from a 339 KB page, much of it the `srcset` lists of 26
images. Those lists are now cut to the widths the ~800 px photos can fill
(`images.deviceSizes` and `imageSizes` in `next.config.ts`); re-measure. On a
phone the home page's LCP element is the hero's lead paragraph, not a
packshot. Accessibility is checked by the browser suite (headings, landmarks,
labels, focus, the mobile drawer, no horizontal scroll) and by
`test/contrast.test.ts`; there is no automated WCAG audit.

What the specification already does to meet them:

- **LCP.** One `priority` image per page: the first hero packshot on the home
  page, the first row of cards on a listing, the main gallery image on a
  product page. Every other image is lazy. Images come from our own host
  through `next/image` with a `sizes` attribute. Two font families, loaded with
  `next/font` and `display: swap`. No motion script above the fold (see "The
  Web Vitals rules"); the client components there are the header's controls,
  the image wrapper and, on a product page, the gallery and the cart panel.
- **CLS.** Every image well has an aspect ratio. Optional card rows keep their
  height. The announcement bar cannot be dismissed. The search field is the
  server's own box, and its typeahead adds only the floating panel. Buttons
  keep their width while pending.
- **Accessibility.** The contrast table above; one `h1` and ordered headings;
  labelled fields with tied errors; a visible focus ring on every ground;
  targets of at least 44 px below `lg` ("The Touch Target Rule"), and from
  `lg` at least 24 by 24 px, 36 px or more for chips and filter rows and 40 px
  or more for card and toolbar controls; no meaning by colour alone; motion
  off under `prefers-reduced-motion`.

## Migration

What existed in the repository and did not meet this document. Until each is
changed, the token values keep it legible. Entries marked **Done** were checked
against the code on 9 October 2026.

- **Done. Clay used for cautions.** `Badge` tone `caution`, `WizardNotice`,
  the recommendation caveat, the removed-product panel, the footer, the
  legal-document notices, the admin markers, the sync page and the journal's
  caution callout use `caution-100` / `caution`; brand taglines use `ink-500`.
  Clay remains only on prices, reduction badges, the promotions band and the
  rail's link to promotions.
- **Done. `Badge` tone `accent`** was `bg-clay-500 text-paper`, 3.10:1. It is
  now `bg-clay-600 text-paper-raised` (7.26:1), the same as tone `reduction`.
- **Done. The home hero** used clay as an accent. It no longer does.
- **Done. Opacity for text** (`text-paper/80`, `text-paper/60`,
  `text-pine-900/80`) no longer appears.
- **Done. Packshot wells** are `bg-well` on the card, the gallery, the hero, the
  search suggestions and the recommendation card.
- **Done. Fields.** The storefront forms, the search field and the admin
  sign-in and reply forms use the shared classes in
  `components/forms/field-styles.ts` or the same treatment: the global focus
  ring and `text-input`.
- **Done. Controls with fixed heights.** Buttons, fields and the search field
  are `min-h-*` with padding.
- **Done. Hex copies of `paper`** — `app/manifest.ts` (`background_color`) and
  `app/opengraph-image.tsx` (`PAPER`) — hold the new `#faf6ee`. The mail
  letterhead holds the palette as hex in one file, `src/emails/theme.ts`,
  because mail clients resolve no custom property; `test/emails.test.ts`
  fails on a colour in a rendered message that is not in it. `pine-900` is
  unchanged (`#002c1d`).

**Phase K, open on 19 October 2026.** The rules above changed before the code;
each entry closes with the milestone named in `IMPLEMENTATION_PLAN.md`.

- **Done (K1, K3, K5). Packs on their photo grounds.** Cut-outs are made
  after each sync, and every card, the product gallery, the hero, the cart's
  lines and the wizard's recommendations stand a pack on its well where one is
  live. The typeahead's 40 px thumbnails keep the photographs, on purpose: a
  pack that small reads the same either way.
- **Done (K2). Literata** loads its optical-size axis at 600 only, and the
  italic accent for one phrase.
- **Done (K2), awaiting the owner's sign-off. The header, drawer and footer
  logo** is the SVG traced from the PNG.
- **Done (K2–K5). Drawings and motion** on the home page, the product
  surfaces, the empty states, the 404, „order sent“, the wizard's result, the
  journal, and gold-numbered steps on the delivery, Vending and Consumables
  pages (no curl there: in a column of prose it read as broken).
- **Done (K4). `espresso-900`** grounds the Vending band and the finder tile.
- **Done (K4). The hover transform** on the brand index's arrow is gone.

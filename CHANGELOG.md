# Changelog

## 0.1.0-beta.2

A design system pass: one 4px grid, one control scale, formulas instead of
hand-tuned numbers, and six new components (field, segmented, stat, empty,
list, skeleton). It starts from `0.1.0-beta.1` and fixes the problems found
while building the GTF platform on it. Class names are kept; tokens and
behaviour that changed are listed under **Compatibility**.

---

## 1. Problems found in the current library

Every item below was measured in `0.1.0-beta.1`.

### Sizing and alignment

| # | Problem | Where | Effect |
|---|---|---|---|
| 1 | No shared scale: 27 distinct `rem` values, several off any grid (`0.35rem` 5.6px, `0.15rem` 2.4px, `0.4375rem` 7px, `0.3125rem` 5px, `2.1875rem` 35px, `4.25rem` 68px) | all components | Designers fill the gaps with their own numbers; the platform overrides `--ui-card-gap: 0.65rem`, `--ui-accordion-padding: 0.55rem 0.75rem`… |
| 2 | Input `md` is **38px**, button and select `md` are **40px**; input `sm` is **30px**, button `sm` **36px** | `input`, `button`, `select` | A search field next to its button never lines up |
| 3 | Input `md` text is 16px, button/select text is 14px | same | Mixed type sizes in one form row |
| 4 | Different paddings for the same job: input 16px, select 14px, textarea 4px/12px | `input`, `select`, `textarea` | Text in a textarea does not start under the text of the input above it |
| 5 | Button sizes jump 28 → 36 → 40 → 44px (8, 4, 4) with 15px/22px text on `lg` | `button` | No rhythm between sizes |
| 6 | Checkbox 16px, radio 18px; checkbox radius = the full `--ui-radius` | `checkbox`, `radio` | A list mixing both is uneven; a 16px box with 6px corners reads as a radio |
| 7 | Avatar sizes 16 / 32 / 36 / 40 / 64px | `avatar` | Irregular steps |
| 8 | Progress heights 3 / 5 / 7 / 9px, with a 1px border inside | `progress` | Half-pixel rendering; a 3px bar shows a 1px value |
| 9 | Table: header padding 14px, cell padding 8px, sides **28px**; every cell `nowrap` + `overflow: hidden` | `table` | Very wide tables; long values cut off silently; no way to scroll |
| 10 | Fieldset legend: margin −8px, padding 10px | `fieldset` | Legend text sits 2px off the fields under it |
| 11 | Dialog footer gap 5px, dialog gap 14px | `dialog` | Off-grid spacing between actions |
| 12 | Sidebar rail 68px, icons 18px in 40px items | `sidebar` (also read by `<uix-sidebar>`) | Icons not centred in the rail |

### Radius

| # | Problem | Effect |
|---|---|---|
| 13 | Button radius = `--ui-radius − 2px`, input radius = `--ui-radius` | A button next to an input has different corners |
| 14 | No concentric radius: a button inside a card, an item inside a menu, an option inside a select picker all use fixed values (`radius / 1.5`, `radius − 2px`) | Inner corners look too round or too sharp depending on padding |

### Tokens resolved on `:root`

| # | Problem | Effect |
|---|---|---|
| 15 | Derived tokens (`--ui-button-radius`, `--ui-input-md-*`, …) are computed once on `:root` and registered with `@property` | Changing `--ui-radius` on a section does not change its buttons and inputs (UIX's theming doc warns about it) |
| 16 | Registered properties always have a value (their `initial-value`), so `var(--ui-x, fallback)` never uses the fallback | Fallbacks written in components are dead code |
| 17 | `em` tokens registered as `<length>` are resolved on `:root`: `--ui-code-font-size: 0.875em` is always 14px | `<code>` inside a heading stays 14px |

### Things that follow the text, but do not

| # | Problem | Effect |
|---|---|---|
| 18 | `<kbd>`: fixed 20px box, 12px text | A key in a heading is tiny; a key in small print is huge and pushes the lines apart |
| 19 | `<code>` inline-block with rem padding | Does not wrap with the text; padding does not scale |
| 20 | Badge: fixed 11px text | Same issue for badges inside text |

### Colour

| # | Problem | Effect |
|---|---|---|
| 21 | Solid variant buttons (`.ui-success`, `.ui-error`…) keep the **page text colour**: black on red in light mode | Fails contrast; the platform added `.primary-action` with white text by hand |
| 22 | Solid badges: same (text = page text colour) | Unreadable solid badges |
| 23 | No way to use the accent colour on a button (`--ui-accent` exists, no variant uses it) | Every product writes its own primary button |
| 24 | Tag links (`a.ui-badge`) get the link underline | Underlined chips |

### Missing pieces (the platform wrote them itself)

| # | Missing | Platform workaround |
|---|---|---|
| 25 | Icons in buttons (size, alignment, padding on the icon side, icon-only square buttons) | `size-9 p-0 inline-grid place-items-center` on each button |
| 26 | Field layout (label, control, hint, error) | `@utility field`, `@utility field-grid` |
| 27 | Accent/primary button | `.primary-action` |
| 28 | Loading state on buttons | none |
| 29 | Button group | none |
| 30 | Segmented control | radio chips (`filter-choice`) |
| 31 | Stats, empty state, list rows | `dl` + Tailwind, `x-empty-state`, `ranking-row` |
| 32 | `.ui-card` only works on `<article>`/`<section>` (`@scope (:is(article, section).ui-card)`) | A `<div class="ui-card">` renders with no border or background |
| 33 | Card section dividers, whole-card links, density | Tailwind borders and wrappers |
| 34 | Scrollable table wrapper | none |

---

## 2. What changed

### Foundations — new `src/_tokens.scss`

- `--ui-unit` (4px) and a spacing scale `--ui-space-1 … --ui-space-16`.
- `--ui-control-xs|sm|md|lg` = 24 / 32 / 40 / 48px, shared by buttons,
  inputs, selects, textareas (inset), segmented controls and the tokens UIX
  reads. 24px is the WCAG 2.5.8 minimum target.
- Type scale `--ui-text-*` with line heights on the unit.
- Radius scale derived from the single `--ui-radius` knob (now 8px):
  `--ui-radius-sm|lg|xl|full`.
- `--ui-icon-xs|sm|md|lg`, `--ui-shadow-sm|md|lg`, `--ui-ease-out|in-out`.
- `--ui-on-accent`, `--ui-on-primary`, `--ui-on-success|info|warning|error`:
  readable text on any colour, computed from the colour's OKLCH lightness
  (`oklch(from c clamp(0, (0.68 − l) × 1000, 1) 0 0)` → white or black), with
  static fallbacks.

### Formulas instead of numbers

- **Optical padding** (buttons, inputs, selects, textareas, badges): the
  inline padding is `(height − 1lh) / 2 + (1lh − 1cap) / 2 + step`, so the
  space beside the capitals matches the space above them for any font.
- **Icon side**: when a control starts (or ends) with an icon, the padding on
  that side becomes `(height − icon) / 2`: the icon is as far from the edge as
  from the top. Lone icon + bare text counts as leading (CSS cannot see text
  nodes); wrap the label in `<span>` to get a trailing icon corrected too.
- **Concentric radius** (`ui.nested-radius` mixin): cards, dialogs and
  fieldsets publish `--ui-nested-radius = max(outer − padding − border,
  outer / 2)` for their children, switching back to the child's own radius
  when the inset reaches twice the outer radius. Buttons, inputs, selects,
  textareas, segmented controls, empty states and lists use it. The select
  picker's options and menu items use the same rule with their container.
- **UIX bridge**: `--ui-input-md-padding-block` is now derived from
  `--ui-control-md`, so `<uix-datetime>`, `<uix-search>` and the other UIX
  fields are exactly as tall as a native input.

### Tokens no longer frozen on `:root`

- Button geometry is no longer defined on `:root`; it is derived on each
  button (from its size class and its container). `--ui-button-radius` and
  `--ui-button-<size>-block-size` still override when set.
- The registrations that made fallbacks dead (`--ui-button-*` sizes and
  radius, `--ui-input-xs|sm|lg|xl-*`, `--ui-select-block-size|padding-*`,
  `--ui-textarea-padding`, `--ui-badge-padding`, `--ui-code-*` geometry) were
  removed. Colour tokens stay registered (they animate).

### Components

- **Button**: control scale; derived padding; `.ui-primary` (strong neutral)
  and `.ui-accent` (brand) variants; solid variants get `--ui-on-*` text;
  icon slot (`svg`, `.ui-icon`, `[class^="gi-"]`); `.ui-icon-only` square
  buttons; `.ui-pill`; `aria-busy="true"` loading state with spinner;
  `.ui-group` for joined buttons/inputs.
- **Input / select / textarea**: same heights and text size as buttons; 16px
  text on touch devices (prevents iOS zoom); `aria-invalid="true"` styling;
  select gets `ui-xs|sm|lg`.
- **Badge**: 16 / 20 / 24px heights (`ui-sm`, default, `ui-lg`); `ui-inline`
  em-based badge for running text; `.ui-accent`; readable solid colours; icon
  sizing; no underline on `a.ui-badge`.
- **Card**: works on any element (`div.ui-card`); concentric children;
  `.ui-card-section` (edge-to-edge divider); edge media; `ui-sm` / `ui-lg`
  density; `.ui-elevated`; whole-card links (`a.ui-card`, `.ui-card-link`
  stretched over the card) with hover and focus ring. Default radius `lg`
  (12px), padding 16px, gap 12px.
- **Keyboard (`kbd`)**: everything in `em`; sits inside the line box; lip and
  edge derived from `--ui-keyboard-face`, so any face colour stays a key, and
  the text picks black or white from it.
- **Code**: inline (wraps with text), em padding and radius, follows the
  text size.
- **Table**: 40px header / 48px rows (`ui-compact`: 40px), hairline row
  separators, cells wrap (`ui-nowrap` to opt out), numeric alignment
  (`.ui-num`, `data-numeric`), `.ui-table-wrap` scroll container that carries
  the frame.
- **Checkbox / radio**: both 16px; checkbox radius `sm`, radio 50%.
- **Avatar**: 24 / 32 / 40 / 48 / 64px, round by default, initials at 40%.
- **Progress**: 4 / 6 / 8 / 12px, no inner border, pill ends, animated value.
- **Dialog / fieldset / menu / sidebar**: paddings and gaps on the grid,
  concentric inner radii; fieldset legend aligned with the content; sidebar
  rail = padding + item + padding (64px) with icons centred.

### New components

| Import | Classes | Replaces in the platform |
|---|---|---|
| `field.css` | `.ui-field`, `.ui-field-hint`, `.ui-field-error`, `.ui-field-optional`, `.ui-field-check`, `.ui-field-grid` | `field`, `field-grid` utilities |
| `segmented.css` | `.ui-segmented` (radios, checkboxes, links with `aria-current`, buttons with `aria-pressed`), `ui-xs` / `ui-sm` / `ui-lg`, `ui-block` | `filter-choice` chips |
| `stat.css` | `.ui-stats`, `.ui-stat`, `.ui-stat-meta` (`ui-up`, `ui-down`) | Tailwind `dl` blocks |
| `empty.css` | `.ui-empty`, `.ui-empty-icon`, `.ui-empty-actions`, `ui-plain` | `x-empty-state` |
| `list.css` | `.ui-list`, `.ui-list-content`, `.ui-list-link`, `.ui-current`, `ui-plain` | `ranking-row`, session rows |
| `skeleton.css` | `.ui-skeleton` (`ui-text`, `ui-circle`) | — |
| root | `.ui-sr-only` | Tailwind `sr-only` |

---

### Second pass (after the first review)

- **Select**: one chevron for every browser. Without `appearance:
  base-select` it is drawn with two gradients in the token colour; with it,
  `::picker-icon` is a masked chevron that turns when open (before: the
  native arrow or the "▼" text glyph). The value is centred and the icon sits
  at the end.
- **Card**: `ui-outline`, `ui-ghost`, `ui-subtle`, and tones `ui-accent`,
  `ui-success`, `ui-info`, `ui-warning`, `ui-error` (with `ui-subtle`).
- **List (`ui-plain`)**: rows keep their side padding and the list is pulled
  out by the same amount, so a highlighted row has room around its text.
- **`.ui-icon`**: inline icons follow the text size everywhere, not only
  inside components.

### Third pass (second review)

- **Groups own their focus** (`.ui-group`, `.ui-segmented`): one ring around
  the whole row (before: the ring sat on the focused part and the neighbour
  clipped it). Inside, a focused button gets its hover tint and a focused
  field a stronger border. New token `--ui-group-focus-tint`.
- **Field padding**: inputs, selects and textareas use one rule for every
  side: inline padding = `(height − 1cap) / 2 − border`, rounded to a whole
  pixel with `round()`. The text sits as far from the side as the capitals
  sit from the top (before: one grid step more, so the text floated away
  from the edge). `--ui-input-md-padding-inline` follows the same rule for
  UIX fields. `type="search"` drops Chrome's white searchfield look.
- **Button padding**: the text side adds one grid step (4px) instead of two,
  and the result is rounded to a whole pixel. A small button with an icon was
  8px on the icon side and 19px on the text side; now 8px and 15px.
- **Select, one size class for everything**: `ui-xs|sm|md|lg` size the field,
  the chevron and the open list (font, row height, inset). The list reads
  like a menu: rows on the grid, the option text lined up with the value in
  the field, a tint on the row under the keyboard or pointer instead of a
  ring, a masked check mark, no empty space under the last row.
  `--ui-select-option-padding` and `--ui-select-option-gap` are no longer
  registered with `@property` (the registration made their fallbacks dead).
- **Segmented**: tokens for gap (4px), padding, background, hover and the
  selected state (`--ui-segmented-*`); `ui-xs` and `ui-lg`; works with
  checkboxes (several on at once, and the gap keeps two selected neighbours
  apart).
- **Date and time fields**: the picker button shows a calendar (date,
  month, week, datetime-local) or a clock (time) in an icon slot, instead of
  up/down arrows on every type. Tokens renamed to `--ui-datetime-icon` and
  `--ui-datetime-icon-size`.
- **Dialog**: centred with `inset: 0; margin: auto` instead of
  `top/left: 50%` + `translate`. The UA gives a modal dialog `right: 0`; with
  `left: 50%` and a width the box was over-constrained and in RTL the browser
  dropped `left`, so the dialog stuck to the right edge (in both directions
  when the page was RTL). The body text gets `line-height: 1.5`, so one line
  no longer overflows by 2px and shows a scrollbar.
- **List**: every row is `position: relative`, so a `.ui-list-link` stretched
  over its row stays in its row (before: when the link was not a direct
  child of the `<li>`, its `::after` covered the page up to the next
  positioned ancestor — in the playground, the whole top area linked to
  `#list`).
- **Slides (new, in carousel)**: `.ui-slides`, one slide at a time with
  previous/next arrows and position dots, looping, no script. The dots are
  radios, so they are focusable and the arrow keys move between them and
  wrap from the last to the first. The box follows the height of the current
  slide. Up to 12 slides.

### Fourth pass (third review)

- **Groups**: corners and seams follow the group's direction, set with
  physical sides from `.ui-group:dir(ltr|rtl)`. A `dir="ltr"` field (a key, a
  URL) inside an RTL group used to round its inner corner and square its
  outer one. Parts no longer overlap by 1px with a z-index on hover: each
  part after the first drops its start border, so the seam is one line that
  never changes colour. A focused field inside a group draws nothing of its
  own; the group's ring is the only focus mark.
- **Select chevron**: the chevron path fills the middle half of its 24-unit
  box, and that empty half added to the side padding (17.5px on the chevron
  side against 14.5px on the text side, measured). The icon box is pulled
  out by that inset, so the ink sits at the padding: now 13.5 / 14.5px. The
  same correction applies to the option check mark.
- **On-colours**: `clamp(0, (0.66 − L) × 10⁶, 1)` instead of
  `(0.68 − L) × 1000`. The old factor left a blend band around the
  threshold, and a colour inside it (GTF dark-theme info `#5b9be6`,
  L 0.68) got grey text. Now it is always pure black or white, and colours
  from L 0.66 up get black.
- **Accordion**: `ui-outline` = border, no fill; `ui-ghost` = neither border
  nor fill, open or not (before: ghost painted a background when open or
  hovered, outline kept only a bottom rule). Ghost tints the summary on
  hover.
- **List `ui-plain`**: no longer pulled out by its row padding. The
  highlighted row stuck out of its card.

### Final fixes

- **Dialog**: a duplicate `@use "../mixins" as ui;` made Dart Sass stop with
  "There's already a module with namespace ui".
- **Sidebar**: items that also carry `.ui-btn` stay start-aligned and keep the
  sidebar's height and padding (the button layer centred them).
- **Docs**: README foundations section, a README for every new component,
  corrected token names in the datetime and keyboard READMEs. The playground
  shows every component, button groups and slides.

### Variant matrix

| Component | outline | dashed | ghost | subtle | elevated | tones |
|---|---|---|---|---|---|---|
| button | ✓ | ✓ | ✓ | ✓ | | primary, accent, success, info, warning, error |
| badge | ✓ | ✓ | ✓ | ✓ | | accent, success, info, warning, error |
| input / select / textarea | ✓ | ✓ | ✓ | ✓ | | invalid |
| card | ✓ (new) | ✓ | ✓ (new) | ✓ (new) | ✓ (new) | accent, success, info, warning, error (new) |
| segmented | | | | | | sizes xs, sm, md, lg; radios or checkboxes |
| accordion | ✓ | | ✓ | | | |
| menu | | ✓ | | | | |

## 3. Compatibility

- `--ui-radius` default 0.375rem → 0.5rem (set it back in your theme to keep
  the old look).
- Button `md` padding and every button/input/select height may move by a few
  pixels (they now share one scale). Input `md` text is 14px on fine pointers.
- Button size tokens (`--ui-button-<size>-block-size|font-size|line-height`),
  `--ui-button-radius`, `--ui-badge-padding` and the `--ui-code-*` geometry
  are no longer set on `:root`; reading them with `getComputedStyle(root)`
  returns empty. Setting them still works.
- Padding is now derived from the height and the text, so these tokens have
  no effect any more: `--ui-button-<size>-padding-inline`,
  `--ui-input-xs|sm|lg|xl-padding-block|inline`,
  `--ui-select-padding-block|inline`, `--ui-select-option-gap`, and the
  keyboard geometry
  (`--ui-keyboard-block-size|font-size|padding|gap|radius|border-width`; the
  key follows the text size).
- Renamed: `--ui-datetime-arrow` → `--ui-datetime-icon`,
  `--ui-datetime-arrow-size` → `--ui-datetime-icon-size`.
- Removed, because nothing read them: `--ui-select-item-padding-block|inline`
  (use `--ui-select-option-padding`), `--ui-select-checkmark-size`,
  `--ui-progress-border` and `--ui-progress-border-width` (progress has no
  inner border), `--ui-pattern-sm|md|lg|xl`, `--ui-sidebar-radius`,
  `--ui-button-base-ring`.
- UIX reads `--ui-button-radius` and some size tokens from `:root`; with
  them unset it falls back to `--ui-radius`, which is the intended value.
- `<code>` is now `display: inline`.
- Tables wrap cell text by default.

## 4. Found in UIX while testing

- `<uix-datetime>` sizes itself with `--ui-input-md-padding-block` around a
  22px segment row, not `--ui-input-md-line-height` (20px). With padding
  derived from the 20px line it is 42px tall instead of 40px; the bridge token
  is derived from 22px for now.

## 5. Not done yet

- Components not used by the platform were left as they were: the carousel
  conveyor, dock, drawer, ribbon, loader, divider, pattern, text, color,
  file, range, number, breadcrumb, accordion, link, scrollbar. Several still
  have off-grid values (loader dots 7px, ribbon padding 35px, dock).
- No automated visual tests yet. The `sign()`-based branch of the nested
  radius is behind `@supports` and falls back to the simple formula where CSS
  `sign()` is missing.


# @gottheflag/ui

A CSS-first component library with useful defaults, native HTML foundations, and deliberately easy customization. Install it, import it, and build—no component runtime or initialization required.

> Status: `0.1.0-beta.2` pre-release. The public API may still receive small refinements before `1.0.0`.

## Install

```sh
pnpm add @gottheflag/ui
```

Import the library defaults and shared design tokens:

```css
@import "@gottheflag/ui";
```

This root import intentionally does **not** include any component. Import every
component independently so each page ships only what it uses:

```css
@import "@gottheflag/ui/button.css";
@import "@gottheflag/ui/dialog.css";
```

Bundlers may use equivalent JavaScript-side CSS imports.

## Quick start

```css
@import "@gottheflag/ui";
@import "@gottheflag/ui/button.css";
@import "@gottheflag/ui/badge.css";
```

```html
<button type="button" class="ui-success">Save changes</button>
<a class="ui-btn ui-outline" href="/docs">Read the docs</a>
<span class="ui-badge ui-info ui-subtle">Beta</span>
```

GTF UI styles native elements where that produces the cleanest accessible contract. Components that need an explicit opt-in use the `ui-*` classes shown in their documentation.

## Foundations

Every size in the library comes from one set of tokens in `src/_tokens.scss`, loaded by the root import. Components derive their inner padding, inner radius and icon gaps from these with formulas, so a button, an input and a select placed side by side share one height and one radius.

| Token | Default | Use |
| --- | --- | --- |
| `--ui-unit` | `0.25rem` | Grid unit. Change it to make the whole library denser or looser. |
| `--ui-space-1` … `--ui-space-16` | 4 … 64px | Spacing between boxes. |
| `--ui-control-xs` / `sm` / `md` / `lg` | 24 / 32 / 40 / 48px | Height of buttons, inputs, selects, segmented controls and UIX fields. |
| `--ui-text-xs` … `--ui-text-4xl` (+ `-lh`) | 12 … 36px | Type scale; every line height is on the grid. |
| `--ui-radius` | `0.5rem` | The single radius knob. `--ui-radius-sm`, `-lg`, `-xl` follow it; `--ui-radius-full` is a pill. |
| `--ui-icon-xs` … `--ui-icon-lg` | 12 … 20px | One icon size per control size. |
| `--ui-shadow-sm` / `md` / `lg` | | Elevation. |
| `--ui-on-primary`, `--ui-on-accent`, `--ui-on-success`, `--ui-on-info`, `--ui-on-warning`, `--ui-on-error` | computed | Text colour on a solid colour: black or white, picked from the colour's lightness. |

Rules the components follow:

- Outer boxes (control heights, gaps between boxes) sit on the 4px grid.
- Inner padding is derived from the box and the text (`1lh`, `1cap`), so text is optically centred whatever the font.
- Parts that live inside text (`kbd`, `code`, inline badges, `.ui-icon`) use `em` and follow the text they are in.
- Boxes that contain rounded children (card, dialog, fieldset, menu) publish `--ui-nested-radius`, so the corners inside are concentric: inner = outer − inset.

The root import also provides two helpers every component assumes: `.ui-icon` (an inline icon that follows the text size) and `.ui-sr-only` (visually hidden, still read by screen readers).

## Customize without fighting the library

Public custom properties handle fast theming:

```css
:root {
	--ui-accent: #c84548;
	--ui-radius: 0.5rem;
}
```

A consumer class can isolate anything from a token adjustment to a complete reskin:

```html
<aside class="ui-sidebar my-product-sidebar">…</aside>
```

```css
.my-product-sidebar {
	--ui-sidebar-width: 20rem;
	--ui-sidebar-icon-size: 1.25rem;
	border-radius: 1rem;
}
```

Library rules live in cascade layers, so ordinary unlayered application CSS wins without selector escalation or `!important`.

## Components

| Component | Public import | Primary contract |
| --- | --- | --- |
| [Accordion](src/accordion/README.md) | `accordion.css` | `details` |
| [Avatar](src/avatar/README.md) | `avatar.css` | `.ui-avatar` |
| [Badge](src/badge/README.md) | `badge.css` | `.ui-badge` |
| [Breadcrumb](src/breadcrumb/README.md) | `breadcrumb.css` | `.ui-breadcrumb` |
| [Button](src/button/README.md) | `button.css` | `button`, `.ui-btn`, `.ui-group` |
| [Card](src/card/README.md) | `card.css` | `.ui-card` |
| [Carousel](src/carousel/README.md) | `carousel.css` | `.ui-carousel`, `.ui-slides` |
| [Checkbox](src/checkbox/README.md) | `checkbox.css` | `input[type=checkbox]` |
| [Code](src/code/README.md) | `code.css` | `code` |
| [Color](src/color/README.md) | `color.css` | `input[type=color]` |
| [Datetime](src/datetime/README.md) | `datetime.css` | date/time inputs |
| [Dialog](src/dialog/README.md) | `dialog.css` | `dialog` |
| [Divider](src/divider/README.md) | `divider.css` | `hr`, `.ui-divider` |
| [Dock](src/dock/README.md) | `dock.css` | `.ui-dock` |
| [Drawer](src/drawer/README.md) | `drawer.css` | `.ui-drawer[popover]` |
| [Empty](src/empty/README.md) | `empty.css` | `.ui-empty` |
| [Field](src/field/README.md) | `field.css` | `.ui-field`, `.ui-field-check`, `.ui-field-grid` |
| [Fieldset](src/fieldset/README.md) | `fieldset.css` | `fieldset` |
| [File](src/file/README.md) | `file.css` | `input[type=file]` |
| [Input](src/input/README.md) | `input.css` | text-like inputs |
| [Keyboard](src/keyboard/README.md) | `keyboard.css` | `kbd` |
| [Link](src/link/README.md) | `link.css` | `a` |
| [List](src/list/README.md) | `list.css` | `.ui-list` |
| [Loader](src/loader/README.md) | `loader.css` | `.ui-loader` |
| [Menu](src/menu/README.md) | `menu.css` | `menu[popover]` |
| [Number](src/number/README.md) | `number.css` | `input[type=number]` |
| [Pattern](src/pattern/README.md) | `pattern.css` | `.ui-pattern` |
| [Progress](src/progress/README.md) | `progress.css` | `progress` |
| [Radio](src/radio/README.md) | `radio.css` | `input[type=radio]` |
| [Range](src/range/README.md) | `range.css` | `input[type=range]` |
| [Ribbon](src/ribbon/README.md) | `ribbon.css` | `.ui-ribbon` |
| [Scrollbar](src/scrollbar/README.md) | `scrollbar.css` | global + utility |
| [Segmented](src/segmented/README.md) | `segmented.css` | `.ui-segmented` |
| [Select](src/select/README.md) | `select.css` | `select` |
| [Sidebar](src/sidebar/README.md) | `sidebar.css` | `.ui-sidebar` |
| [Skeleton](src/skeleton/README.md) | `skeleton.css` | `.ui-skeleton` |
| [Stat](src/stat/README.md) | `stat.css` | `.ui-stats`, `.ui-stat` |
| [Table](src/table/README.md) | `table.css` | `table` |
| [Text](src/text/README.md) | `text.css` | `.ui-text-*` |
| [Textarea](src/textarea/README.md) | `textarea.css` | `textarea` |

## CSS-only runtime

The published package contains CSS only and has zero runtime dependencies. Components use semantic HTML and native browser state such as `:checked`, `:open`, `:popover-open`, `:hover`, `:focus-visible`, and `:active`.

Application code may change application data or native element state, but it never unlocks a missing GTF UI styling feature. The playground script controls playground tools only.

For a disabled link, omit `href` and add `aria-disabled="true"`; use a native disabled `<button>` for actions.

## Browser support

GTF UI targets modern browsers. Narrower-support features—typed `attr()`, Anchor Positioning, customizable Select, and CSS sibling functions—are progressive enhancements. Components remain usable when an enhancement is unavailable.

## Accessibility

Prefer the documented native element, keep visible labels or accessible names, and preserve keyboard behavior. GTF UI provides presentation and state styling; the application remains responsible for meaningful labels, valid document structure, and product-specific announcements.

## Development

```sh
pnpm install
pnpm build
pnpm playground
```

`pnpm build` compiles the defaults-only root and every independent component entrypoint. Changes between releases are listed in [CHANGELOG.md](CHANGELOG.md).

## License

[Apache-2.0](LICENSE)

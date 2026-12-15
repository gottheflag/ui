# Segmented

A row of choices in one track. Radios for one choice, checkboxes for several; links or buttons for navigation. Sizes `ui-xs`, `ui-sm`, default, `ui-lg`; `ui-block` fills the width. Focus is drawn once around the track and the focused item takes the hover tint.

## Import

```css
@import "@gottheflag/ui/segmented.css";
```

## Example

```html
<div class="ui-segmented" role="radiogroup" aria-label="Status">
  <label><input type="radio" name="s" checked><span>All</span></label>
  <label><input type="radio" name="s"><span>Unsolved</span></label>
  <label><input type="radio" name="s"><span>Solved</span></label>
</div>
```

Tokens: `--ui-segmented-gap`, `--ui-segmented-padding`, `--ui-segmented-radius`, `--ui-segmented-bg`, `--ui-segmented-fg`, `--ui-segmented-hover-bg`, `--ui-segmented-selected-bg`, `--ui-segmented-selected-fg`, `--ui-segmented-selected-border`.

## Customization

Add a consumer class when the change should affect only one instance, or set the tokens on `:root`. Ordinary unlayered application CSS takes precedence over the library layer.

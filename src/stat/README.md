# Stat

A labelled number. Use inside a `<dl>`: each `.ui-stat` is a `div` with `dt` and `dd`, plus an optional meta line.

## Import

```css
@import "@gottheflag/ui/stat.css";
```

## Example

```html
<dl class="ui-stats">
  <div class="ui-stat">
    <dt>Points</dt>
    <dd>1,240</dd>
    <span class="ui-stat-meta ui-up">+120 this week</span>
  </div>
</dl>
```

`ui-up` and `ui-down` colour the meta line. An icon in `dt` follows the text size.

## Customization

Add a consumer class when the change should affect only one instance, or set the tokens on `:root`. Ordinary unlayered application CSS takes precedence over the library layer.

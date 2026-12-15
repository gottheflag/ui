# List

Rows with a leading part, content and a trailing part, separated by hairlines, in a framed box. For rankings, sessions and activity feeds. A `.ui-list-link` makes the whole row clickable.

## Import

```css
@import "@gottheflag/ui/list.css";
```

## Example

```html
<ul class="ui-list">
  <li>
    <span class="ui-avatar ui-sm">A</span>
    <div class="ui-list-content"><a class="ui-list-link" href="/u/alice">Alice</a><small>12 solves</small></div>
    <strong>1,240</strong>
  </li>
  <li class="ui-current" aria-current="true">…</li>
</ul>
```

`ui-plain` drops the frame and keeps the row padding, so a highlighted row has room around its text.

## Customization

Add a consumer class when the change should affect only one instance, or set the tokens on `:root`. Ordinary unlayered application CSS takes precedence over the library layer.

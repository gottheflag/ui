# Skeleton

Placeholder shapes while content loads. Text lines are 1em tall inside a 1lh row, so a skeleton paragraph has the height of the real one.

## Import

```css
@import "@gottheflag/ui/skeleton.css";
```

## Example

```html
<span class="ui-skeleton ui-text"></span>
<span class="ui-skeleton ui-circle" style="inline-size:2.5rem"></span>
<div class="ui-skeleton" style="block-size:8rem"></div>
```

The shimmer stops with `prefers-reduced-motion`.

## Customization

Add a consumer class when the change should affect only one instance, or set the tokens on `:root`. Ordinary unlayered application CSS takes precedence over the library layer.

# Empty

An empty state: icon, title, one sentence and the next action. Use it instead of a bare "None".

## Import

```css
@import "@gottheflag/ui/empty.css";
```

## Example

```html
<div class="ui-empty">
	<span class="ui-empty-icon"><svg class="ui-icon">…</svg></span>
	<h3>No trusted devices</h3>
	<p>Devices you trust at the authenticator prompt appear here.</p>
	<div class="ui-empty-actions">
		<button type="button">Learn more</button>
	</div>
</div>
```

`ui-plain` drops the frame.

## Customization

Add a consumer class when the change should affect only one instance, or set the tokens on `:root`. Ordinary unlayered application CSS takes precedence over the library layer.

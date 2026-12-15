# Field

A label, a control, an optional hint and an error, spaced on the 4px grid. Two fields side by side with `ui-field-grid`; a checkbox or radio with its label with `ui-field-check`.

## Import

```css
@import "@gottheflag/ui/field.css";
```

## Example

```html
<div class="ui-field">
  <label for="name">Name <span class="ui-field-optional">Optional</span></label>
  <input id="name" aria-describedby="name-hint">
  <p class="ui-field-hint" id="name-hint">Shown on your profile.</p>
</div>

<div class="ui-field-grid">
  <div class="ui-field">…</div>
  <div class="ui-field">…</div>
</div>

<label class="ui-field-check"><input type="checkbox"><span>Remember me</span></label>
```

A control with `aria-invalid="true"` takes the error colour; put the message in `.ui-field-error`.

## Customization

Add a consumer class when the change should affect only one instance, or set the tokens on `:root`. Ordinary unlayered application CSS takes precedence over the library layer.

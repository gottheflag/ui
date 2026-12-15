# Carousel

A CSS-native scrolling carousel with optional sibling-function enhancements.

## Import

```css
@import "@gottheflag/ui/carousel.css";
```

## Example

```html
<div class="ui-carousel" aria-label="Featured items">
  <article class="ui-card">One</article>
  <article class="ui-card">Two</article>
  <article class="ui-card">Three</article>
</div>
```

## Customization

Add a consumer class when the change should affect only one instance:

```css
.my-carousel {
  --ui-carousel-gap: 1rem;
  --ui-carousel-padding: 1rem;
}
```

All public defaults are listed in [`_variables.scss`](./_variables.scss). Ordinary unlayered application CSS takes precedence over the library layer.



## Slides

One slide at a time, with previous/next arrows and position dots, looping, without script. The dots are radios: they are focusable, the arrow keys move between them and wrap from the last to the first. Each arrow is a set of labels, one per slide, pointing at that slide's neighbour. The box takes the height of the current slide. Up to 12 slides.

```html
<div class="ui-slides" role="region" aria-roledescription="carousel" aria-label="Tips">
  <div class="ui-slides-track">
    <article>…</article> <article>…</article> <article>…</article>
  </div>
  <div class="ui-slides-controls">
    <span class="ui-slides-prev"><label for="t-3">‹</label><label for="t-1">‹</label><label for="t-2">‹</label></span>
    <span class="ui-slides-dots">
      <input type="radio" name="t" id="t-1" checked aria-label="1 / 3">
      <input type="radio" name="t" id="t-2" aria-label="2 / 3">
      <input type="radio" name="t" id="t-3" aria-label="3 / 3">
    </span>
    <span class="ui-slides-next"><label for="t-2">›</label><label for="t-3">›</label><label for="t-1">›</label></span>
  </div>
</div>
```

Tokens: `--ui-slides-gap`, `--ui-slides-speed`, `--ui-slides-offset`, `--ui-slides-dot-size`, `--ui-slides-dot-active-size`, `--ui-slides-dot`, `--ui-slides-dot-active`, `--ui-slides-arrow-size`, `--ui-slides-arrow-bg`, `--ui-slides-arrow-border`, `--ui-slides-arrow-fg`.

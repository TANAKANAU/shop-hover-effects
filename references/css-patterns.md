# CSS Patterns

## Soft Product Swap

Use for most goods and apparel. The frame owns the dimensions; the images only cross-fade.

```css
.product-card {
  transition:
    transform 180ms ease,
    border-color 180ms ease,
    box-shadow 180ms ease,
    background-color 180ms ease;
}

.product-media {
  position: relative;
  aspect-ratio: 1 / 1;
  overflow: hidden;
}

.product-media img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  padding: var(--product-media-padding, 1rem);
  object-fit: contain;
  transform-origin: 50% 50%;
  transition: opacity 180ms ease, filter 180ms ease;
}

.product-media .back,
.product-media .variant {
  opacity: 0;
}

@media (hover: hover) and (pointer: fine) {
  .product-card[data-effect="soft"]:hover .front,
  .product-card[data-effect="soft"]:focus-visible .front {
    opacity: 0;
  }

  .product-card[data-effect="soft"]:hover .back,
  .product-card[data-effect="soft"]:focus-visible .back {
    opacity: 1;
  }
}
```

## Sparkle Overlay

Use sparkle as an overlay. Do not move the product image.

```css
.product-card[data-effect="sparkle"] .product-media::after {
  position: absolute;
  inset: 0;
  content: "";
  background: linear-gradient(
    115deg,
    transparent 34%,
    rgb(255 255 255 / 0%) 42%,
    rgb(255 255 255 / 70%) 48%,
    rgb(255 255 255 / 0%) 60%,
    transparent 68%
  );
  opacity: 0;
  pointer-events: none;
  transform: translateX(-72%);
  transition: opacity 220ms ease, transform 520ms ease;
}

@media (hover: hover) and (pointer: fine) {
  .product-card[data-effect="sparkle"]:hover .product-media::after,
  .product-card[data-effect="sparkle"]:focus-visible .product-media::after {
    opacity: 1;
    transform: translateX(72%);
  }
}
```

## Responsive Shop Grid

```css
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: clamp(0.875rem, 2vw, 1.5rem);
}

.product-title,
.product-price,
.product-actions {
  min-width: 0;
}
```

## Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  .product-card,
  .product-media img,
  .product-media::after {
    transition: none;
  }
}
```

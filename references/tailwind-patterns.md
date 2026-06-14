# Tailwind Patterns

## Soft Product Swap

```tsx
<a className="group/product block transition-[transform,border-color,box-shadow,background-color] duration-200 motion-reduce:transition-none">
  <div className="relative aspect-square overflow-hidden">
    <img className="absolute inset-0 h-full w-full object-contain p-4 transition-opacity duration-200 group-hover/product:opacity-0 group-focus-visible/product:opacity-0 motion-reduce:transition-none" />
    <img className="absolute inset-0 h-full w-full object-contain p-4 opacity-0 transition-opacity duration-200 group-hover/product:opacity-100 group-focus-visible/product:opacity-100 motion-reduce:transition-none" />
  </div>
</a>
```

Use the same `p-*`, `object-contain`, `aspect-*`, and positioning classes for every switchable image.

## Sparkle Overlay

Use a pseudo-element utility pattern, a child overlay element, or a component-level CSS class. Keep the product image fixed and animate only the overlay.

## Shop Grid

```tsx
className="grid grid-cols-[repeat(auto-fit,minmax(min(100%,16rem),1fr))] gap-4 md:gap-6"
```

Use `min-w-0` for product titles and action rows, `line-clamp-*` only when the project already supports it, and direct mobile actions when hover-only controls would hide purchase paths.

---
name: shop-hover-effects
description: Design and implement shop-safe product image swaps and ecommerce hover/focus effects. Use automatically when the user provides two or more product/goods images labeled or implied as front/back, 正面/背面, 表/裏, before/after, color variants, apparel sizes, merch previews, acrylic stands, stickers, T-shirts, product cards, shop pages, or purchasable goods previews. Handles soft fades, sparkle/glint overlays, stable media frames, touch fallbacks, CTA states, price/stock states, wishlist controls, and responsive collection grids.
---

# Shop Hover Effects

## Mission

Create shop-safe interaction effects that help users inspect and buy products without causing image jumps, layout shift, inaccessible controls, or misleading affordances.

## Core Workflow

1. Identify the selling context: product listing, product detail page, merch preview, apparel variant, collection grid, campaign page, or checkout-adjacent UI.
2. Inspect product assets before choosing an effect:
   - Two images named or described as front/back, 正面/背面, 表/裏, or before/after: automatically create a stable product image swap.
   - Same crop and scale: front/back swap, color variant, zoom, or sparkle overlay may work.
   - Different crop, size, or alignment: use soft fade, contained frame, side-by-side preview, or explicit thumbnails.
   - Apparel/T-shirts: assume size and mockup alignment may vary; prioritize stable containment.
3. Choose the least disruptive effect that communicates the product clearly.
4. Add equivalent keyboard focus, touch behavior, and reduced-motion handling.
5. Verify no image jump, text overflow, horizontal page overflow, or layout shift at mobile, tablet, and desktop widths.

## Effect Selection

- **Soft fade**: Default for goods, apparel, acrylic stands, stickers, keychains, prints, front/back images, color variants, and any asset set with uncertain alignment.
- **Sparkle/glint**: Use for limited drops, idol/magical/premium reveals, sale campaign emphasis, or celebratory shop moments. Apply it as an overlay above the product, not by moving the product image.
- **Zoom**: Use only for high-resolution product inspection when the crop and frame are stable. Keep zoom small and avoid hiding important product edges.
- **Slide/reveal**: Use for technical before/after comparisons or deliberate comparison UI. Avoid it for mismatched apparel mockups.
- **Flip/card turn**: Use only when the user asks for a playful reveal and both sides are normalized to the same frame.
- **No motion**: Use for checkout, payment, dense inventory tables, low-confidence assets, or accessibility-sensitive flows.

When unsure, choose soft fade.

## Product Image Stability

- Put all switchable product images in one fixed-ratio media frame.
- Use `object-fit: contain` for goods and apparel unless intentionally using lifestyle photography.
- Keep identical padding, width, height, transform origin, and anchor across switchable images.
- Do not animate image dimensions, frame dimensions, padding, margins, grid tracks, or typography during product image swaps.
- Avoid scale transforms on the product itself when T-shirt sizes, garment mockups, front/back artwork, or variant images may differ.
- If assets are visibly misaligned, show front/back or variants side by side on touch devices and use thumbnails or segmented controls for precise switching.

## Shop Component Rules

- Product cards may lift subtly on hover, but the image frame, price, title, badge, and CTA positions must remain stable.
- Product-card hover must never hide price, availability, required options, or legal/sale conditions.
- CTA buttons need states for default, hover, focus-visible, active, disabled, loading, and sold out.
- Wishlist, quick-view, and add-to-cart controls must be keyboard reachable and at least 44px on touch screens.
- Sale, limited, preorder, sold-out, and low-stock badges must not shift when hover effects run.
- Use hover to reveal optional secondary actions only if primary purchase information remains visible without hover.
- On touch devices, expose essential actions directly; do not depend on hover-only content.

## Reference Selection

- Read `references/css-patterns.md` for plain CSS, CSS modules, Sass, or styled-components.
- Read `references/tailwind-patterns.md` for Tailwind projects.
- Read `references/verification.md` before final checks.

## Expected Output

When giving guidance, include:

- Selected effect type and why it fits the product assets
- Product image frame rules
- Product-card states and CTA states
- Touch behavior and keyboard behavior
- Reduced-motion behavior
- Responsive behavior for listing grids and product detail layouts
- QA checklist for image stability and purchase clarity

When implementing code, keep the effect scoped to shop components and preserve the shop's existing visual system.

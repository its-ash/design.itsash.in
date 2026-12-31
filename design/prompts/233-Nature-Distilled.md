# THEME: Nature Distilled
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Natural, Distilled, Warm, Handmade; 2025+ Handmade Warmth; muted earthy tones, organic textures, artisan quality, sustainable
- brand: "Nature Distilled" (fictional sustainable artisan brand for handcrafted, plant-based home and self-care goods); all copy in English, realistic (no lorem ipsum)

## TOKENS
- light: `--primary: #C67B5C` (Terracotta: decorative fills, icon tiles, borders, badges; never body text on cream); `--primary-deep: #A0522D` (heading/accent text on light); `--primary-action: #8B4513` (Earth Brown: primary button bg paired with `--bg-primary` text); `--secondary: #6B7B3C` (Olive Green: secondary accents, outlines, highlights); `--bg-primary: #F5F0E1` (Soft Cream; never `#ffffff`, use `#fefefe` if near-white needed); `--bg-secondary: #EAE0CC` (Sand Beige: cards, alternating bands); `--bg-sand: #D4C4A8` (decorative fills, dividers, texture bands); `--text-primary: #3A2D23`; `--text-secondary: #6B5B4B`; `--text-success: #557032`; `--text-error: #A93E2A`; `--border-default: rgba(139, 69, 19, 0.22)`; `--border-success` / `--border-error` derived from `--text-success` / `--text-error`; `--focus-ring: #A0522D`
- dark: Full dark mode mandatory (overrides source "partial" note; `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`, `localStorage` key `nature-distilled-theme`): `--bg-primary: #211A14`; `--bg-secondary: #2B221A`; `--bg-sand: #3A2E22`; `--text-primary: #F5F0E1`; `--text-secondary: #CBBDA7`; `--primary: #D89B7E`; `--primary-deep: #E0A88C`; `--primary-action: #C67B5C` (paired with `#211A14` text); `--secondary: #A9BC77`; `--border-default: rgba(245, 240, 225, 0.16)`; deeper warm shadows; all pairs pass WCAG AA (4.5:1 normal, 3:1 large >=24px or >=19px bold)
- shape: `--radius-sm: 8px`, `--radius-md: 16px`, `--radius-lg: 24px`, `--radius-organic: 58% 42% 55% 45% / 48% 56% 44% 52%`; `--shadow-sm: 0 2px 10px rgba(58, 45, 35, 0.08)`, `--shadow-md: 0 10px 28px rgba(58, 45, 35, 0.16)` (darker in dark mode); `--spacing-gap: 1.5rem`; `--z-header: 20`, `--z-dropdown: 30`, `--z-modal: 50`, `--z-toast: 60`; centered max-width container `72rem`
- motion: `--transition-fast: 160ms`, `--transition-normal: 320ms`, `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; card hover `translateY(-2px)`; hero blob gentle float + transform-only scroll parallax (<=12px, `requestAnimationFrame`-throttled); global CSS noise grain overlay `body::after` (`feTurbulence` data-URI or radial-gradient speckle, `opacity ~ 0.05`, `pointer-events: none`, adapts per theme); `prefers-reduced-motion` disables parallax, float, shimmer, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Nunito Sans'` (400/600/700/800), `--font-display: 'Fraunces'` via Google Fonts `<link>`
- scale: fluid `clamp()` typography; hand-authored CSS in `@layer` order: tokens -> base/reset -> layout -> components -> utilities (no framework CDN)
- icons: Google Material Symbols Rounded via `<link>`; glyphs: `eco`, `spa`, `check`, `star`, `close`, `expand_more`, `arrow_forward`, `light_mode`, `dark_mode`, `progress_activity`, `local_shipping`, `recycling`, `menu`

## COMPONENT OVERRIDES
- btn: `.btn` pill-shaped (`border-radius: 999px`), `.btn--primary` (`--primary-action` fill), `.btn--secondary` (1.5px solid `--secondary`, transparent bg), `.btn--ghost` (underline hover), `.btn--danger` if destructive action added; `:focus-visible` 2px `var(--focus-ring)` 3px offset; loading rotates `progress_activity` or CSS spinner
- card: `.card` (`--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`, `padding: var(--spacing-gap)`), hover `translateY(-2px)` + `--shadow-md`, `:focus-within` border -> `--primary-deep`; `.card--feature` (terracotta-tinted `--radius-organic` icon tile); `.card--testimonial` (quote, 48px `picsum.photos` seeded avatar, name, role, 5 filled `star` icons + `aria-label="Rated 5 out of 5"`); `.card--pricing` + `.card--featured` (2px `--primary` border, "Most Popular" `.badge`, slight scale/elevation >=1024px); `.skeleton` sand-toned `@keyframes shimmer`; `.empty-state` centered icon in `--radius-organic` blob
- other: `.input-group` in Footer (`align-items: stretch` exception); FAQ `<button aria-expanded>`/`region` or `<details>`/`<summary>` (`grid-template-rows: 0fr -> 1fr`, `expand_more` 180deg); optional modal uses `--z-modal`, `close` icon, focus trap

## SECTIONS
- header: sticky translucent `--bg-primary` + backdrop-filter blur + bottom border (`--z-header`); `eco` icon + "Nature Distilled" in `--font-display`; links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle (`light_mode`/`dark_mode`); compact CTA; mobile hamburger (`menu`, `--z-dropdown`)
- hero: eyebrow badge, `h1` (`--font-display`) with one `--primary-deep` accent word, subcopy, primary + secondary CTAs, trust row ("100% natural · Small-batch handmade · Plastic-free"); layered organic CSS gradient blobs (`--radius-organic`) with grain texture, float, <=12px rAF scroll parallax; optional seeded `picsum.photos` hero image
- features: 3 `.card--feature` cards ("Sustainably Sourced", "Small-Batch Handmade", "Plastic-Free & Refillable") with Material Symbols
- how_it_works: 3 steps with organic numbered badges (01/02/03), dashed desktop connector line, stacked mobile
- testimonials: 3 `.card--testimonial` items in 3 -> 2 -> 1 grid
- pricing: 3 tiers ("Seedling", "Bloom" featured, "Harvest") with `check` feature lists; featured = `.btn--primary`, others = `.btn--secondary`
- faq: 5-6 Q&As on sourcing, materials, shipping, returns, sustainability
- cta: full-width warm gradient band (`#B5651D` -> `#C67B5C`), cream display heading, one primary button (cream bg, clay text, AA verified)
- footer: brand blurb + newsletter `.input-group`; 3 link groups (Company / Support / Legal: About, Contact, FAQ, Shipping, Returns, Privacy, Terms); Material Symbol social icons; dynamic copyright year; `href="#"` allowed for out-of-scope routes

## DO / DONT
- do: render global `body::after` CSS noise grain (`opacity ~ 0.05`) in both themes; keep full dark mode complete despite source "partial" label; verify AA contrast on all pairs
- dont: use `--primary` (`#C67B5C`) for body text on cream; use `#ffffff`; put inline `<svg>` in HTML (CSS data-URI `feTurbulence` permitted as texture only) or use emoji icons

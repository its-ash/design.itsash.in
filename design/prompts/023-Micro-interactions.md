# THEME: Micro-Interactions (Glass & Soft UI)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glass & Soft UI; tactile craft, snappy 50-100ms feedback, soft aurora atmosphere, full Light & Dark themes
- brand: Fictional micro-interaction design toolkit (e.g., "Pulse"); realistic English marketing copy demonstrating the interaction craft it sells

## TOKENS
- light: `--primary: #6366F1` (soft indigo); `--secondary`: soft teal accent (sparingly); `--bg-primary`: soft cool off-white e.g. `#f4f6fb` (near-white `#fefefe`, never `#ffffff`); `--bg-secondary`, `--text-primary`, `--text-secondary`, `--border-default`, `--border-error`, `--border-success` (dark text on light); `--text-success: #22C55E`; `--text-error: #EF4444`; `--text-warning: #F59E0B`; `--glass-bg: rgba(255,255,255,0.62)`; `--glass-border: rgba(255,255,255,0.55)`; `--glass-blur: 18px`; `--glass-highlight`: inset top edge light; `@supports not (backdrop-filter: blur(1px))` raises glass opacity to ~0.92
- dark: Both `@media (prefers-color-scheme: dark)` and `.dark` on `<html>`; deep navy `#0b1020` base with muted glowing aurora blobs at reduced opacity; `--glass-bg: rgba(15,20,35,0.6)`; `--glass-border: rgba(255,255,255,0.12)`; light text on dark backgrounds
- shape: `--radius-sm: 12px`; `--radius-md: 18px`; `--radius-lg: 26px`; `--shadow-sm`, `--shadow-md`, `--shadow-soft` (large-blur, low-opacity, layered), `--shadow-lifted` (deepens/softens on hover, never hardens); `--spacing-gap`; `--z-header: 90`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300` (no hardcoded z-index)
- motion: `--transition-fast: 80ms` (50-100ms hover/press feedback); `--transition-normal: 160ms` (surface movements <=160ms); entrance reveals 200-300ms with 40-60ms child stagger (no animation >400ms); `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1)` (small tactile pops only); theme toggle 150ms rotate/fade crossfade

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (headings, 500-700, `--font-heading`) + `Inter` (body, 400-600, `--font-base`); pure custom CSS in `style.css` with `@layer` (`reset -> tokens -> base -> components -> utilities`), no Tailwind CDN
- scale: fluid `clamp()` sizing; strict `h1`->`h3` hierarchy
- icons: Google Material Symbols Rounded; signature glyphs: sun/moon (theme toggle), `progress` (loading), `check_circle` (success), `error` (invalid), `star` (5-star ratings), social icons

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--ghost`, `.btn--danger` (distinct in both themes); hover 10-20% lightness shift via `color-mix(in srgb, var(--primary), white 14%)` (never hue-jump) + deepened soft shadow, 80ms, gated behind `@media (hover: hover) and (pointer: fine)`; active `scale(0.97)` with `--ease-spring`, 80ms; `.is-loading` swaps label for CSS border spinner or animated `progress` icon; `.is-success` shows `check_circle` in `--text-success` ~1.2s then reverts; `.is-error` short shake keyframe + `--text-error`; coarse-pointer haptic `navigator.vibrate(8)` on press
- card: `.card` glass surface (`backdrop-filter: blur(var(--glass-blur)) saturate(160%)`, `--glass-bg`, 1px `--glass-border`, `--glass-highlight`); `--radius-lg`; hover `translateY(-2px)` + `--shadow-lifted` (100ms) + optional pointer-following radial highlight via JS `--mx`/`--my` (hover-capable only, off under reduced motion); `.card--skeleton` shimmer sweep
- other: `.modal` backdrop fade + panel scale 0.96->1 (~120ms); `.input-group` valid (`check_circle` + `--border-success`) / invalid (`error` + `--border-error`), email validated on blur & submit; FAQ `grid-template-rows: 0fr -> 1fr` (~150ms), chevron rotates 90deg in 100ms; toast at `--z-toast`, slide-up 150ms, 3s auto-dismiss; scroll reveal `.is-visible` (`translateY(12px)->0`) via `IntersectionObserver` once

## SECTIONS
- header: sticky glass header intensifying blur/shadow on `.is-scrolled` (150ms); logo (Material icon + wordmark), anchor links with 80ms underline-grow hover, theme toggle (`aria-pressed`), "Get started" `.btn--primary`; mobile 3-span hamburger morphing to X (150ms) -> dropdown at `--z-dropdown`
- hero: `h1` + subheadline, dual CTA (`.btn--primary` "Get started free" + `.btn--ghost` "See it in action" smooth-scroll to Features), interactive glass playground demo panel (live button, toggle switch, like/heart counter showing button states), trust row (stat chips / "Trusted by" line), staggered entrance
- features: 3 glass cards (e.g. 50ms feedback engine, gesture support, tactile state system), Material icon, title, 2-line copy, hover lift + pointer highlight + staggered reveal
- how_it_works: 3 numbered steps in glass circles connected by soft dashed line on desktop, sequential scroll reveal
- testimonials: 3-slide swipeable carousel (Pointer Events ~40px threshold + snap, coarse-pointer `navigator.vibrate(8)` on swipe commit, 44px prev/next + real dot buttons `aria-current`, optional 6s auto-advance pausing on hover/focus, `aria-roledescription="carousel"` / `role="group"` `"slide"`); avatar initials in colored glass circles (no external images), name, role, 5-star Material `star` rating
- pricing: 3 tiers (Starter free, Pro highlighted "Most popular", Team); monthly/annual toggle with animated sliding thumb (100ms) + amber (`#F59E0B`) "Save 20%" badge; prices swap with fade-slide micro-animation; tier CTAs open "Start with [Plan]" confirmation modal running loading->success
- faq: 5-6 product questions accordion (`grid-template-rows`, 90deg chevron)
- cta: centered glass panel, headline, `.input-group` email capture (inline validation, loading->success, toast), one-line privacy microcopy
- footer: brand + tagline, 3-4 link groups (Product, Company, Resources, Legal), Material Symbols social icons, copyright
- extra: fixed soft "aurora" page background (2-3 large blurred radial-gradient blobs: primary hue + pastel complements; muted glow on `#0b1020` in dark)

## DO / DONT
- do: use `color-mix()` 10-20% lightness shifts on hover; gate hover effects behind `@media (hover: hover) and (pointer: fine)` and pair touch `:active` with `navigator.vibrate(8)`; keep glass opacity at WCAG AA (4.5:1) with `@supports not (backdrop-filter)` 0.92 fallback; pair state colors with icons
- dont: place body text over densest aurora blob; jump hues on hover; harden shadows on hover; hijack pinch-zoom or block scroll; exceed 400ms on any animation; use `#ffffff` or Tailwind CDN

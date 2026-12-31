# THEME: Split Pastel
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: playful, youthful, approachable energy; friendly English microcopy, generous whitespace, rounded everything
- brand: playful/creative product (e.g., design-tool or creative-workspace brand); real English copy only

## TOKENS
- light: `--primary: #f5e6dc` (peach, `.split-left`); `--secondary: #e4dff0` (lavender, `.split-right`); `--white: #fefefe` (never `#ffffff`); `--text-primary: #1a1a1a` (paired with all pastel/light surfaces); `--badge-mint: #c8f0d8`; `--badge-yellow: #f0f0c8`; `--badge-pink: #f0d4e0`; semantic tokens `--bg-primary`, `--bg-secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: theme override (replaces light-only source); muted peach/lavender-tinted dark surfaces (`#2a2430`, `#241f28`) + dark-tinted split-hero panels with light pastel text; `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`, `localStorage` persistence, visible toggle (`aria-pressed`, `aria-label="Toggle dark mode"`)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg: 24px` (cards/surfaces); pill CTAs `border-radius: 999px`; badges `border-radius: 20px`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`
- motion: `--transition-fast`, `--transition-normal: 250ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; stacking `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Outfit` (`--font-base`); 400/500 body, 700/800 display headings
- scale: `Outfit` 800 hero headline; badge text `0.85rem`
- icons: Google Material Symbols only (inline `<svg>` and local icon files forbidden); used in badges, feature cards, rotating FAQ chevrons, social links, form/modal UI

## COMPONENT OVERRIDES
- btn: `.btn-primary` full pill (`border-radius: 999px`) with peach or dark fill per contrast pairing; `.btn-secondary`, `.btn-danger` distinct in light and dark modes
- card: flex layout, subtle border + `--shadow-sm`, `--bg-secondary` or `#fefefe` surface, `--radius-lg` (`24px`), hover `translateY(-2px)` + elevated shadow
- other: `.badge` (`inline-flex; align-items: center; gap: 6px; padding: 6px 14px; border-radius: 20px; font-size: 0.85rem`) in `.badge-mint` (`#c8f0d8`), `.badge-yellow` (`#f0f0c8`), `.badge-pink` (`#f0d4e0`) with Material Symbol icon + `#1a1a1a` text; `.grid-overlay` (`20px 20px` `rgba(0,0,0,0.03)` grid lines)

## SECTIONS
- header: logo, nav links, theme toggle, pill primary CTA; collapses to column flex menu on mobile
- hero: full-viewport 50/50 vertical split (`.split-left` `#f5e6dc` peach, `.split-right` `#e4dff0` lavender + `.grid-overlay`), stacks single-column `<768px`; `Outfit` 800 headline, subheadline, 2 CTAs, scattered decorative badge pills
- features: 3 flex cards with Material Symbols, playful badge pills, hover elevation
- how_it_works: 3 numbered step cards connected visually via flex layout
- testimonials: 3 quote cards with CSS initials-circle avatars (no external images), names, roles
- pricing: 3 tiers; middle tier highlighted with "Most Popular" badge pill; feature list + CTA per tier; optional plan-comparison modal
- faq: search input + 5-6 real Q&A accordion items with rotating Material Symbol chevron
- cta: centered flex email capture (`aria-live` valid/invalid feedback) + pill CTA
- footer: brand, secondary links (`About`, `Privacy`, `Terms`, `Contact`), Material Symbol social links, copyright

## DO / DONT
- do: pair `#1a1a1a` text on all light/pastel surfaces; scatter `.badge-mint`/`.badge-yellow`/`.badge-pink` pills across hero, features, and pricing; build layouts with Flexbox defaulting to `align-items: center`; keep one consistent naming convention (BEM or fixed utility classes)
- dont: use pure `#ffffff` (use `#fefefe`), inline `<svg>` or local icon files, external avatar images, lorem ipsum, mixed naming conventions, or light-on-light / dark-on-dark pairings

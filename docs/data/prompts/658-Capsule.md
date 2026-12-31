# THEME: CAPSULE
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: modular, Y2K, pastel-pop, pill-shaped, playful, optimistic, warm bone, 2020s modern; sticker-like Y2K chrome rendered as flat solid pastel capsule shapes; stadium silhouettes everywhere
- brand: invent one coherent fictional product concept fitting "Capsule" (e.g. capsule-wardrobe or capsule-content planning app); original English copy, no lorem ipsum

## TOKENS
- light: default; `--primary: #E85D4E` (coral); `--secondary: #C4D94E` (lime); `--accent-lavender: #C5B5E0`; `--accent-sky: #8BB4F7`; `--accent-violet: #A06CE8`; `--bg-primary: #F5F5F0` (warm bone); `--bg-secondary: #fefefe` (near-white, never `#ffffff`); `--text-primary: #1A1A1A`; `--text-secondary` (AA-safe warm gray); `--text-success`; `--text-error`; `--border-default` (warm, e.g. `#E5E0D3`); `--border-error`; `--border-success`; pairing: bone/`#fefefe`/lime/lavender/sky + `#1A1A1A`; coral `#E85D4E` fills + `#1A1A1A` text (`#fefefe` on coral only for large display type)
- dark: overrides source "None" via `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; deep warm charcoal `#1A1A18` bg, bone `#F5F5F0` text, brightened pastels (`#F07A6C` coral, `#D4E876` lime, `#D5C8EC` lavender, `#A3C6FA` sky, `#B98CF0` violet) paired w/ dark text on pastel fills; `localStorage` persisted + visible pill toggle w/ `aria-pressed` and `aria-label`
- shape: `--radius-pill: 999px` (signature for buttons, badges, nav, inputs, cards); `--radius-sm: 12px`; `--radius-md: 24px`; `--radius-lg: 40px` (fallback for tall cards only if 999px clips); `--shadow-sm`, `--shadow-md` (subtle lift); `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 200ms`; `--transition-normal: 250ms`; `--ease-standard`; optional `--ease-playful: cubic-bezier(0.34, 1.56, 0.64, 1)` for pop micro-interactions

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Bodoni Moda', serif` (hero headlines, section titles, prices); `--font-base: 'Space Grotesk', sans-serif` (body/UI) via Google Fonts
- scale: fluid `clamp()` sizing; zero horizontal overflow from 320px up
- icons: Google Material Symbols (Rounded); glyphs: `check`, chevron, close, social buttons (no inline SVGs or local icons)

## COMPONENT OVERRIDES
- btn: pill `--radius-pill`, padding `0.5rem 1.5rem`, min 44x44px; focus ring via CSS variables (e.g. `--accent-sky`); `.btn-danger` visually distinct from coral in both themes
- card: capsule silhouette (`--radius-pill` where content allows, `--radius-lg` fallback for tall content), solid rotating pastel-pop fills (feature trio: lime, lavender, sky), subtle borders, `--shadow-sm`, generous padding; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border `--primary`
- other: `.badge-pill` eyebrow/category chips (`border-radius: 999px; padding: 0.5rem 1.5rem`) in rotating pastels on every section; pill-shaped `.input-group` input; `.modal` spec applies to mobile nav drawer + any popups; Tailwind `@layer`/`@apply` or custom CSS mapped to tokens + BEM

## SECTIONS
- header: sticky floating pill navbar (brand, links, pill theme toggle, CTA button); collapses on mobile into icon-triggered drawer following modal dialog rules (`role="dialog"`, `aria-modal`, focus trap, `Esc`/backdrop close)
- hero: rotating `.badge-pill`, Bodoni Moda display headline, dual CTAs, pure-CSS decorative flat solid pastel capsule shapes (no external images)
- features: 3 `.card`s in solid lime (`#C4D94E`), lavender (`#C5B5E0`), sky (`#8BB4F7`)
- how_it_works: 3 numbered pill steps (`1`-`2`-`3`) in coral, lime, and violet
- testimonials: capsule quote cards; avatars as solid pastel circles w/ initials (no external images)
- pricing: 3 capsule tiers; prices in Bodoni Moda; middle tier highlighted w/ pastel fill + "Most Popular" pill badge; feature lists w/ Material `check` icons
- faq: accordion w/ pill trigger rows (`aria-expanded` buttons), CSS `grid-template-rows` or `max-height` animated expand/collapse, rotating Material chevron
- cta: final CTA w/ pill-shaped email `.input-group` exercising all states + `aria-live` feedback
- footer: brand block, grouped secondary links, Material-symbol social buttons, copyright line

## DO / DONT
- do: rotate the full pastel-pop palette as solid flat blocks across sections/cards; pair `#1A1A1A` dark text on coral and pastel fills
- dont: no gradients; no `#ffffff`; no inline SVGs or external images (use pure-CSS capsule shapes & initials circles); no `.btn-danger` that looks like coral

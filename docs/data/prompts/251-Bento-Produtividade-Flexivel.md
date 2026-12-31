# THEME: Flexible Productivity Bento
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS modular productivity (2026+ "Smart Organization"); bento grid layouts with rounded cards, soft shadows, card-expansion hover micro-interactions, smooth organized transitions, light blue & mint green accents
- brand: Short brandable English product name (e.g., "BentoFlow"); English-only corporate/SaaS marketing copy; no lorem ipsum or generic filler ("Feature 1")

## TOKENS
- light: `--primary: #ADD8E6` (Light Blue fills/badges); `--primary-strong: #1F6F82` (links, focus rings); `--secondary: #98FB98` (Mint Green fills/accents); `--secondary-strong: #1E7A4E`; `--accent-yellow: #FFFACD`; `--accent-peach: #FFDAB9`; `--accent-lavender: #E6E6FA`; `--bg-primary: #F0F2F5` (Soft Gray page bg); `--bg-secondary: #FEFEFE` (cards; never `#FFFFFF`); `--text-primary: #333333`; `--text-secondary: #5B6472`; `--text-on-fill: #333333`; `--text-success: #1E7A4E`; `--text-error: #C63C3C`; `--border-default: #E3E7EC`; `--border-error: #E0A3A3`; `--border-success: #B5E3C6`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`: `--primary: #ADD8E6` & `--secondary: #98FB98` keep pastel fills with `--text-on-fill: #333333`; `--primary-strong: #8FD6E8`; `--secondary-strong: #8FE0B0`; `--accent-yellow: #333224`; `--accent-peach: #352A24`; `--accent-lavender: #2A2736`; `--bg-primary: #17191E`; `--bg-secondary: #21242B`; `--text-primary: #F1F3F6`; `--text-secondary: #A6ADB8`; `--text-success: #8FE0B0`; `--text-error: #FF9C9C`; `--border-default: #343943`; `--border-error: #6E3B3B`; `--border-success: #2F5B45`; `--shadow-sm: 0 4px 8px rgba(0,0,0,0.40)`; `--shadow-md: 0 12px 28px rgba(0,0,0,0.55)`
- shape: `--radius-sm: 8px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--radius-full: 999px`; `--shadow-sm: 0 4px 8px rgba(0,0,0,0.05)`; `--shadow-md: 0 12px 28px rgba(0,0,0,0.10)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`; hand-written CSS (no framework); flat lowercase hyphenated class convention + `.is-*` states (never BEM `__`/`--` or camelCase); mandatory spec classes `.bento-grid-container` (CSS Grid exception), `.bento-card`, `.card-expand-hover`
- motion: `--transition-fast: 0.15s ease-in-out`; `--transition-normal: all 0.3s ease-in-out`; `--ease-standard: ease-in-out`; IntersectionObserver `.is-visible` scroll-reveal; reduced motion disables transforms, shimmer, and scroll animations

## TYPOGRAPHY & ICONS
- fonts: `--font-base: "Inter", sans-serif` (Google Fonts Inter 400, 500, 600, 700, 800)
- scale: `h1` `clamp(2rem, 5vw, 3.5rem)` weight 800 tight line-height; `h2` `clamp(1.5rem, 3vw, 2.25rem)` weight 700; body `1rem` / `1.6`
- icons: Google Material Symbols Rounded (`font-variation-settings: 'FILL' 1` for filled stars); glyphs: `grid_view`, `light_mode`, `dark_mode`, `star`, `check`, `check_circle`, `error`, `progress`, `close`

## COMPONENT OVERRIDES
- btn: `.btn` + `.btn-primary` (`--primary` fill, `--text-on-fill`), `.btn-secondary` (`--secondary` fill, ink text), `.btn-ghost` (transparent, `1px` `--border-default`), `.btn-danger`; `--radius-md`, weight 600; hover brightness + `--shadow-sm` to `--shadow-md`; focus `2px solid var(--primary-strong)` offset `2px`; active `scale(0.97)`; `.is-loading`/`.is-success`/`.is-error`
- card: `.bento-card` (`--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`, flex column); `.card-expand-hover` hover `translateY(-4px) scale(1.02)` + `--shadow-md` + border shift toward pastel tint + subtle icon-chip scale; focus-within `--primary-strong` border + soft ring; tint classes `.tint-blue`, `.tint-mint`, `.tint-yellow`, `.tint-peach`, `.tint-lavender`; `.skeleton` shimmer & `.empty-state` centered icon + text demonstrated in hero preview
- other: FAQ `.faq-trigger` + `.faq-answer` CSS `grid-template-rows: 0fr -> 1fr`, chevron rotates 180deg; optional demo lightbox modal at `--z-modal`

## SECTIONS
- header: sticky (elevates on scroll), `grid_view` logo + name, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, `.btn-primary` "Get started", mobile hamburger
- hero: desktop bento split; left: H1, subhead, `.btn-primary` "Start for free" + `.btn-ghost` "See how it works", trust line ("Free forever plan · No credit card required"); right: CSS-built mini bento dashboard preview (task cards, progress bars, calendar chip, `.empty-state` "No tasks scheduled" mini-card) with pastel tints, initial `.skeleton` shimmer removed by JS, `.card-expand-hover` on each tile
- features: `.bento-grid-container` (1 col mobile, 2 tablet, asymmetric spans with 1 featured wider card on desktop) with 3 `.bento-card`s: modular boards & views, customizable widgets & dashboards, flexible workflows & automation; pastel icon chips (blue/mint/lavender), `h3`, copy, "Learn more" link
- how_it_works: 3 step cards with numbered pastel badges `01` / `02` / `03`, Material icon, title, copy; optional CSS-only desktop connector; staggered scroll reveal
- testimonials: 3 `.bento-card`s in varied pastel tints; 5 filled `star` icons, quote, CSS initials avatar circle, name + role
- pricing: Monthly/Annual segmented billing toggle (`aria-pressed`, animated price update + `aria-live` announcement, annual shows "Save 20%" badge); 3 tiers Free, Pro (featured "Most popular" badge, pastel tint or elevated shadow/scale, `.btn-primary`), Team (`.btn-ghost`); `check` icon feature lists
- faq: 5-6 Q&As (customization limits, integrations, pricing, data portability, offline access, security), single column max-width ~720px
- cta: full-width band; light mode: Light Blue to Mint pastel gradient with ink text; dark mode: dark surface with subtle pastel glow & light text; `h2`, subcopy, `.input-group` email form + `.btn-primary`, secondary "View pricing" link
- footer: brand block (logo + tagline), 3 link columns (Product -> in-page anchors; Company -> About, Careers, Contact; Resources -> Blog, Help Center, Privacy, Terms), Material Symbol social links, JS dynamic copyright year (do not duplicate newsletter form here)

## DO / DONT
- do: use flat lowercase hyphenated classes + `.is-*` states; include `.bento-grid-container`, `.bento-card`, `.card-expand-hover`, `.skeleton`, `.empty-state`; pair pastel button/badge fills with `#333333` in both modes and darken tinted card surfaces in dark mode
- dont: mix BEM (`__`/`--`) or camelCase into class names; use `#FFFFFF` (use `#FEFEFE` for cards, `#F0F2F5` for light page bg); duplicate the newsletter form in the footer; output Portuguese copy

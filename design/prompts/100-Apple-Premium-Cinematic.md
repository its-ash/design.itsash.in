# THEME: Apple Premium Cinematic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Premium minimalism, cinematic, product-hero, binary light/dark alternation (2024-2026 Apple Premium); keywords: SF Pro, pill CTA, translucent glass nav, extreme whitespace, billboard headlines; Swiss/minimalist grid discipline
- brand: Invent one coherent fictional premium product concept; Apple-tonality English copy (short, confident, benefit-led billboard headlines); no lorem ipsum, no non-English text

## TOKENS
- light: `--primary:#0071e3` (Apple Blue pill CTA); `--secondary:#2997ff` (links/accents on black sections); `--bg-primary:#f5f5f7` (Light Gray page base); `--bg-secondary:#fefefe` (elevated card surfaces); `--text-primary:#1d1d1f`; `--text-secondary:#6e6e73`; `--text-success:#248a3d`; `--text-error:#d70015`; `--border-default:#d2d2d7`; `--border-error:#d70015`; `--border-success:#248a3d`; binary context tokens: `--section-dark-bg:#000000`, `--section-dark-text:#ffffff` (constant both themes; `#ffffff` text-on-dark only), `--section-light-bg:#f5f5f7`, `--section-light-text:#1d1d1f`, `--section-light-muted:#6e6e73`, `--link-on-light:#0066cc`, `--link-on-dark:#2997ff`, `--nav-bg:rgba(0,0,0,0.8)`
- dark: `--primary:#0071e3`; `--secondary:#2997ff`; `--bg-primary:#000000`; `--bg-secondary:#1d1d1f`; `--text-primary:#f5f5f7`; `--text-secondary:#a1a1a6`; `--text-success:#30d158`; `--text-error:#ff453a`; `--border-default:#424245`; `--border-error:#ff453a`; `--border-success:#30d158`; `--section-dark-bg:#000000`; `--section-dark-text:#ffffff`; `--section-light-bg:#1d1d1f`; `--section-light-text:#f5f5f7`; `--section-light-muted:#a1a1a6`
- shape: `--radius-pill:980px`; `--radius-sm:8px`; `--radius-md:18px`; `--radius-lg:28px`; `--shadow-sm:0 2px 12px rgba(0,0,0,0.05)`; `--shadow-md:0 10px 30px rgba(0,0,0,0.10)` (subtle on light sections; hairline borders instead of shadows on black sections); `--spacing-gap:1.5rem`; `--section-padding:clamp(5rem, 12vw, 9.5rem)`; max-width `~980px` centered; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.25, 0.1, 0.25, 1)`; optional subtle fade-up via `IntersectionObserver` (content visible without JS)

## TYPOGRAPHY & ICONS
- fonts: Load Google Fonts `Inter` (`400, 500, 600, 700`) bound to `--font-base` / `--font-display`; stack `'SF Pro Display', 'SF Pro Text', 'Inter', 'Helvetica Neue', Arial, sans-serif` (SF Pro proprietary, Inter loaded substitute)
- scale: Display `h1` `clamp(2.25rem, 6vw, 3.5rem)` (`56px` desktop), weight `600`, `line-height:1.07`, `letter-spacing:-0.28px`; body `17px` / `1.47` / weight `400`; muted secondary `14-15px`
- icons: Google Material Symbols Rounded (`<link>`); `dark_mode`/`light_mode`, chevrons/arrows, `check`, stars; raw inline SVGs, local icon files, and emoji icons forbidden

## COMPONENT OVERRIDES
- btn: Pill radius `--radius-pill` (`980px`), weight `500-600`; `.btn--primary` `#0071e3` fill + white text, hover `#0066cc`; `.btn--ghost` link-style "Learn more >" (`#0066cc` light sections, `#2997ff` black sections) + arrow icon; `.btn--large` hero scale; `.btn--danger` visually distinct red in both themes; focus-visible outline using `--primary`/`--secondary` visible on both black and light fields
- card: `--bg-secondary`, hairline `--border-default`, `--radius-lg` (`28px`); black-section cards override surface/border tokens for dark context; hover `translateY(-2px)` + subtle shadow on light sections, border-brightening on black sections; CSS shimmer `.card--skeleton`
- other: Fixed translucent dark glass navbar (`height:~48px`, `background:var(--nav-bg)`, `backdrop-filter:saturate(180%) blur(20px)` + `-webkit-backdrop-filter`, `@supports` solid `rgba(0,0,0,0.8)` fallback, mobile hamburger slide-down panel closing on `Esc` with `aria-expanded`); FAQ accordion (`grid-template-rows:0fr -> 1fr` 300ms + rotating chevron or `<details>`); optional email capture in Final CTA/Footer; NO modals, popups, toasts, or carousels

## SECTIONS
- header: Fixed translucent dark glass navbar (`z-index:var(--z-dropdown)`): wordmark left, anchor links, `.theme-toggle`, mobile hamburger menu
- hero: Black (`#000000`) field; billboard `h1` (`56px / 600 / 1.07 / -0.28px`), subhead, `.btn--primary` pill (`#0071e3`) + `.btn--ghost` "Learn more >" (`#2997ff`), pure CSS product hero (layered gradients, blurred orbs, or CSS-drawn device silhouette on solid field), extreme whitespace
- features: Light (`#f5f5f7` light / `#1d1d1f` dark) field; `h2` + subhead; 3-card grid (`1 col -> 3 col`), each with large accent Material Symbol, `h3`, concise copy
- how_it_works: Black (`#000000`) field; 3 steps with large typographic numerals `01 / 02 / 03`, title + copy; vertical stack mobile, horizontal row desktop, optional CSS connector line
- testimonials: Light (`#f5f5f7` / `#1d1d1f`) field; 3-quote grid with author, role, CSS-initials circular avatar (no external images), accessible star rating (`aria-label`)
- pricing: Black (`#000000`) field; 3 tier cards on elevated dark surfaces with hairline borders; middle tier highlighted with badge; `check` icon list + CTA per tier; optional monthly/annual switch (`aria-checked`)
- faq: Light (`#f5f5f7` / `#1d1d1f`) field; 5-6 accessible accordion items
- cta: Black (`#000000`) field; billboard headline, subhead, primary pill CTA + ghost link, optional email capture
- footer: Light (`#f5f5f7` / `#1d1d1f`) field; grouped secondary columns (Product, Company, Support, Legal), hairline top border, copyright line

## DO / DONT
- do: Alternate binary sections (`#000000 <-> #f5f5f7` light mode; `#000000 <-> #1d1d1f` dark mode) via `.section--dark`/`.section--light` BEM modifiers, reserve `#0071e3` strictly for primary CTAs, verify AA contrast across both themes and both section contexts, use hand-written CSS (Tailwind only via `@layer`/`@apply` mapped to tokens if used)
- dont: Never use `#ffffff` as a background (text-on-dark only), never add modals/popups/toasts/carousels, never use drop shadows on black sections, never use arbitrary Tailwind values, never use external hero images when CSS art suffices

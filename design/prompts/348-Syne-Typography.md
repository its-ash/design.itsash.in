# THEME: Syne Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Typography-Driven, Modern Experimental; confident, editorial, art-center / type-foundry voice; **full dark mode only**; strictly left-aligned text everywhere; pure typographic hierarchy built from scale, weight, whitespace, hairline rules, and oversized numerals.
- brand: Coherent fictional experimental type foundry or design studio (original English copy across all sections).

## TOKENS
- light: NONE. Explicit Dark-Only exception (`Light` disabled / `Dark` full): do NOT build a light theme, `.dark` class, `prefers-color-scheme` light variant, or theme toggle/`localStorage` persistence; keep variables on `:root` for future extensibility.
- dark: Default and only theme on `:root`; `--primary: #FFFFFF` (foreground / CTA surface); `--secondary: #0B2B43` (deep navy canvas); `--bg-primary: #0B2B43`; `--bg-secondary: #123A5A`; `--text-primary: #FFFFFF`; `--text-secondary: rgba(255, 255, 255, 0.72)`; `--border-default: rgba(255, 255, 255, 0.16)`; `--text-success: #4ADE80`; `--text-error: #FF7A7A`; `--border-success: rgba(74, 222, 128, 0.5)`; `--border-error: rgba(255, 122, 122, 0.5)`; near-white surfaces (primary buttons, featured pricing card) use `#fefefe` paired with `#0B2B43` text (pure `#FFFFFF` permitted for text only).
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (sharp, graphic corners); `--shadow-sm: 0 4px 12px rgba(0, 0, 0, 0.35)`; `--shadow-md: 0 12px 32px rgba(0, 0, 0, 0.45)`; `--spacing-gap: clamp(1.25rem, 3vw, 2rem)`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `prefers-reduced-motion: reduce` disables transforms, spins, shimmer, smooth scrolling.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Syne', sans-serif` (Google Fonts weights 400;500;600;700;800 via `<link>`) used for all text.
- scale: `--text-display: clamp(3.25rem, 9vw, 8rem)`; `--text-h2: clamp(2.25rem, 5vw, 4.25rem)`; `--text-h3: clamp(1.5rem, 3vw, 2.25rem)`; `--text-body: clamp(1rem, 1.1vw, 1.125rem)`; `--text-small: 0.875rem`; `--text-micro: 0.75rem`; display H1/H2 & oversized numerals: `font-weight: 700; letter-spacing: -0.04em; line-height: 0.9`; body: weight 400-500, `line-height: 1.6`, `letter-spacing: normal`, `--text-secondary`; micro-labels (eyebrows, index labels, nav items, buttons, attributions): uppercase, weight 600, `letter-spacing: 0.1em`, `--text-micro`.
- icons: Google Material Symbols Outlined (`<span class="material-symbols-outlined">`); glyphs: `menu`, `progress`, `check`, `expand_more`.

## COMPONENT OVERRIDES
- btn: Tailwind CSS (CDN permitted if used, or layered custom CSS) with `@layer`/`@apply` mapped to variables; `.btn--primary` (`#fefefe` bg, `#0B2B43` text), `.btn--ghost` (transparent, `1px var(--border-default)`, white text), `.btn-danger` (error-red border & text); uppercase micro-label style; hover brightness/`--shadow-sm`; `:focus-visible` `outline` with `var(--primary)`; active `scale(0.97)`.
- card: Flex-column, `--bg-secondary` or transparent with `1px var(--border-default)`, `--radius-md`, generous padding; interactive hover `translateY(-2px)` + shadow/border shift (static cards border-color shift only); `:focus-within` border highlights toward `var(--primary)`; card/pricing grids use `align-items: stretch` for equal-height columns.
- other: `.input-group` conditional only if email capture is included; FAQ is inline accordion (never modal); CSS-only graphic accents (hairlines, index labels, outlined ghost text, numerals); BEM naming (`.card__title`, `.card--featured`, `.btn--primary`, `.faq__item`, `.faq__panel`).

## SECTIONS
- header: Sticky; wordmark in Syne 800; anchors (Features, How It Works, Testimonials, Pricing, FAQ); one `.btn--primary` CTA; mobile `menu` panel (no theme toggle).
- hero: Full-viewport solid `var(--bg-primary)` (`#0B2B43`); isolated typographic composition centered in viewport spanning ~50-60% scale; uppercase eyebrow, `--text-display` H1 (Syne 700, `-0.04em`, `0.9` leading, strictly left-aligned), `--text-secondary` subline, `.btn--primary` + `.btn--ghost`; optional CSS-only hairline rule or oversized outlined numeral.
- features: Index label ("01 - Features" micro-label) + H2; 3 `.card`s in flex row -> single column, each with Material Symbol, H3, copy.
- how_it_works: 3 steps marked by oversized Syne numerals (`01 / 02 / 03`) as graphic elements, hairline rules between steps, left-aligned H3 + copy.
- testimonials: 3 quote blocks in flex row -> column; large quote text in Syne 500-600, micro-label attribution (name + role), hairline separators.
- pricing: 3 `.card` tiers (`align-items: stretch`); middle tier `.card--featured` inverted (`#fefefe` surface, `#0B2B43` text, "Most popular" micro-label, `.btn--primary`); outer tiers use ghost buttons; large Syne price, feature list with `check` icons.
- faq: 5-6 inline accordion items (`<button aria-expanded>` + rotating `expand_more`, CSS `grid-template-rows` or `max-height` transition).
- cta: Full-width isolated typographic statement mirroring hero treatment (display headline + `.btn--primary`).
- footer: Top hairline border; wordmark; 2-3 columns of secondary links (Product, Company, Legal; `href="#"` allowed only where no destination exists); small print and copyright.

## DO / DONT
- do: Keep all text on the page strictly left-aligned; use `#fefefe` for near-white surfaces paired with `#0B2B43` text; use pure CSS hairlines, numerals, and outlined text for graphic accents.
- dont: No photography, no illustrations, no gradients, no raw inline SVGs, no emoji icons; never center-align text content; never add a light theme or theme toggle; never use a modal for FAQ.

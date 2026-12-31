# THEME: Scandinavian Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Calm, monochrome, spacious, restrained Nordic "quiet UI"; visual hierarchy built from a black ink opacity ladder over near-white canvas; zero gradients, zero decorative shadows, zero all-caps text, left-aligned text everywhere, sentence case everywhere, max one filled primary action per section
- brand: Invent one coherent fictional Nordic-named focus/writing/workspace tool (e.g., "Nordlys" or "Hviske"); calm concise English sentence-case copy; no lorem ipsum

## TOKENS
- light: Default; `--primary: #000000`; `--secondary: rgba(0, 0, 0, 0.64)`; `--bg-primary: #fefefe` (substitutes `#FFFFFF`); `--bg-secondary: #f6f6f6`; `--text-primary: #000000`; `--text-secondary: rgba(0, 0, 0, 0.64)`; `--text-tertiary: rgba(0, 0, 0, 0.44)` (large text >=18px or micro-copy only); `--text-success: #1e6b4f`; `--text-error: #b3261e`; `--border-default: rgba(0, 0, 0, 0.10)`; `--border-strong: rgba(0, 0, 0, 0.24)`; `--border-error: #b3261e`; `--border-success: #1e6b4f`; `--fill-hover: rgba(0, 0, 0, 0.05)`; `--fill-pressed: rgba(0, 0, 0, 0.09)`
- dark: Inverted monochrome (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`); `--primary: #fefefe`; `--secondary: rgba(254, 254, 254, 0.64)`; `--bg-primary: #0a0a0a`; `--bg-secondary: #161616`; `--text-primary: #fefefe`; `--text-secondary: rgba(254, 254, 254, 0.64)`; `--text-tertiary: rgba(254, 254, 254, 0.42)`; `--border-default: rgba(254, 254, 254, 0.14)`; `--border-strong: rgba(254, 254, 254, 0.30)`; `--fill-hover: rgba(254, 254, 254, 0.06)`; `--fill-pressed: rgba(254, 254, 254, 0.10)`; `--text-success: #8fd3ae`; `--text-error: #f2b8b5`; `--border-error: #f2b8b5`; `--border-success: #8fd3ae`
- shape: `--radius-sm: 6px`; `--radius-md: 8px`; `--radius-lg: 12px` (strictly 6-12px); `--shadow-sm: none`; `--shadow-md: none`; `--spacing-gap: 24px` (8px rhythm); section vertical padding `clamp(4rem, 8vw, 9rem)`; `--z-dropdown: 40`; `--z-modal: 60`; `--z-toast: 80`
- motion: `--transition-fast: 150ms ease-out`; `--transition-normal: 240ms ease-out`; `--ease-standard: ease-out` (never >300ms); `prefers-reduced-motion: no-preference` enables `scroll-behavior: smooth`; `prefers-reduced-motion: reduce` disables all transitions/animations/scroll-behavior

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter:wght@400;500;600` -> `--font-base: 'Inter', sans-serif`; weights 400-600 ONLY (700-900 forbidden)
- scale: Body line-height 1.5-1.6, measure 55-68ch; display weight 600, letter-spacing `-0.01em` (display sizes only), hero `h1` max-width ~18-22ch, line-height 1.1; sentence case everywhere (zero all-caps)
- icons: Google Material Symbols Outlined (`opsz,wght,FILL,GRAD@24,400,0,0`); glyphs: `dark_mode`, `light_mode`, `format_quote`, `check`, `error`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (`--primary` bg + `--bg-primary` text, hover dims via ~86% ink overlay), `.btn--ghost` (transparent, `1px solid var(--border-strong)`, hover `var(--fill-hover)`, active `var(--fill-pressed)`), `.btn--small` (44px min-height); sentence-case weight 500; focus-visible: `outline: 2px solid var(--primary); outline-offset: 2px`; `.btn--loading`: 16px `currentColor` CSS border spinner; `.btn--danger` uses `--text-error` + `--border-error`
- card: Flexbox column `align-items: flex-start`, `background: var(--bg-primary)`, `1px solid var(--border-default)`, `--radius-lg`; hover: `translateY(-2px)` with zero shadow change; focus-within: border becomes `var(--border-strong)`; `.card--featured`: `border-color: var(--primary)`; `.card--skeleton`: `var(--bg-secondary)` blocks with quiet opacity pulse (0.5 to 1, no gradient shimmer); `.card--empty`
- other: Clean custom CSS (no Tailwind/frameworks), strict BEM; Flexbox ONLY for page layout (NO CSS Grid; multi-card rows use `flex-wrap: wrap` + `flex: 1 1 280px`, `align-items: stretch` exception on rows, `flex-start` on card/step/quote interiors); `.input-group__field` hover uses `var(--fill-hover)`

## SECTIONS
- header: Sticky (`--bg-primary`, 1px `--border-default` bottom, `--z-dropdown`); text-only weight-600 wordmark, inline nav (Features, How it works, Pricing, FAQ), theme toggle, one `.btn--primary.btn--small` ("Get started"); <640px hides nav links (present in footer)
- hero: Left-aligned; small sentence-case intro in `--text-secondary`, weight-600 `h1` (`-0.01em`, 18-22ch, lh 1.1), 55-68ch subcopy, `.btn--primary` + `.btn--ghost`; purely typographic or optional single `https://picsum.photos` photo with `filter: grayscale(1)`
- features: Heading + 1-paragraph intro + 3 cards in wrapping flex row; 44px quiet icon tile (hover `var(--fill-hover)`), weight-600 sentence-case title, <=3-line description in `--text-secondary`
- how_it_works: 3 steps (`01 / 02 / 03` in `--text-tertiary`), title + short description, `1px solid var(--border-default)` top border per step, vertical stack on mobile
- testimonials: 3 `blockquote`s (`--text-primary` quote, `--text-secondary` `figcaption`/cite name + role), 1px top border, optional subtle `format_quote` in `--text-tertiary`
- pricing: 3 tiers; middle tier `.card--featured` (`border-color: var(--primary)`) with sentence-case "Most popular" badge (`--primary` bg, `--bg-primary` text, `--radius-sm`) and sole `.btn--primary`; others use `.btn--ghost`; `check` feature bullets
- faq: 5 accordion items (`h3 > button.faq__trigger` + `expand_more` rotating 180deg + `role="region"`), first open by default, `Esc` closes open item when focused inside
- cta: Display heading, supporting paragraph, `.input-group` email capture with sole filled `.btn--primary` submit (~800ms loading -> `aria-live` success)
- footer: 1px top border; brand + 1-line description + 2-3 columns (Product, Company, Resources) with section anchors + bottom bar (copyright + Privacy, Terms, Contact); link hover applies `var(--fill-hover)` with `--radius-sm`

## DO / DONT
- do: Enforce 8px spacing rhythm, sentence case, left alignment, and max one filled primary CTA per section; use `flex-wrap: wrap` (`flex: 1 1 280px`) for responsive multi-card rows
- dont: Never use `#ffffff` (use `#fefefe`); never use font weights 700-900; never use all-caps anywhere (including nav, buttons, badges, footer); never use gradients, decorative shadows, gradient shimmers, or CSS Grid layout

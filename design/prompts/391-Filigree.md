# THEME: Filigree
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: intricate, lace-like, luxurious, arabesque, Renaissance craftsmanship; refined editorial English voice
- brand: luxury craftsmanship landing page (tiers e.g. Apprentice / Artisan / Master); decorative filigree inline SVGs & `border-image` ornaments permitted

## TOKENS
- light: default; `--primary:#C9A84C` (Antique Gold), `--secondary:#B76E79` (Rose Gold), `--bg-primary:#FFF8E7` (Cream), `--bg-secondary:#F5ECD7` (Warm Ivory), `--text-primary:#2C2C2C` (Deep Charcoal), `--text-secondary:#722F37` (Burgundy), `--text-success:#8A9A5B` (Sage), `--text-error:#722F37`, `--border-default:#C9A84C`, `--border-success:#8A9A5B`, `--border-error:#722F37`, `--accent-silver:#C0C0C0`; near-white `#fefefe` only, never `#ffffff`
- dark: `@media (prefers-color-scheme: dark)` & `html.dark`; `--bg-primary:#2C2C2C`, `--bg-secondary:#3A3A3A`, `--text-primary:#F5ECD7`, `--text-secondary:#C9A84C`, borders `#C9A84C` at reduced alpha
- shape: small angular/ornate radii `--radius-sm:2px`, `--radius-md:4px`, `--radius-lg:8px`; `--shadow-sm:0 2px 15px rgba(201,168,76,0.15)`, `--shadow-md:0 4px 24px rgba(201,168,76,0.25)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:250ms`, `--transition-normal:500ms`, `--ease-standard:cubic-bezier(0.25,0.8,0.25,1)`; IntersectionObserver 500ms scroll-reveal adding `.is-visible` (disable transforms & shimmer under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `Cormorant` (display/headings, ligatures enabled), `Cormorant Garamond` or `Inter` (body, bound to `--font-base`); body `letter-spacing:0.06em`, `line-height:1.8`
- scale: mobile-first stacking below `768px`
- icons: Google Material Symbols for all functional icons (`light_mode`, `dark_mode`, `progress`); inline SVG exception waived ONLY for decorative filigree ornaments (borders, corner arabesques, swirling flourishes, lace overlays) marked `aria-hidden="true"`, or CSS `border-image` filigree patterns

## COMPONENT OVERRIDES
- btn: `.btn-primary` (`#C9A84C` gold bg, charcoal text), `.btn-outline` (`1px #C9A84C` border, transparent bg), `.btn-danger` (burgundy, distinct in both themes); `:hover` subtle metallic gold gradient sheen (`background-position` shift) + `--shadow-sm`; `:focus-visible` `outline:2px solid var(--primary); outline-offset:2px`; loading spins Material `progress` icon
- card: `--bg-secondary`, `1px solid var(--primary)`, `--shadow-sm`, small radius, absolutely-positioned top-left & bottom-right arabesque SVG corner ornaments; `:hover` `translateY(-2px)` + `--shadow-md` + intensified gold border; `.card--skeleton` shimmer; no `.card--empty` needed
- other: Tailwind CSS via CDN with custom `@layer` block mapping utilities to CSS variables + generic classes (`.btn`, `.card`, `.section-title`, `.ornament`); `0.5-1px` gold section divider lines; `.field-error` for forms; `<details>/<summary>` or ARIA button accordion animated via `max-height` at `--transition-normal`

## SECTIONS
- header: brand, nav, sun/moon theme toggle (`light_mode`/`dark_mode`, `aria-label:"Toggle dark mode"`, `localStorage` `theme` key)
- hero: filigree frame (`border-image` pattern + corner arabesques), low-opacity `pointer-events:none` lace-like SVG overlay, Cormorant headline with ligatures, editorial copy, CTAs
- features: 3 cards with corner arabesque SVG ornaments
- how_it_works: 3 steps
- testimonials: quotes on ornate cards
- pricing: 3 tiers (`"Apprentice"`, `"Artisan"`, `"Master"`); middle tier visually emphasized (`"Most Cherished"` badge), per-tier CTAs
- faq: accessible `max-height` accordion (500ms)
- cta: email capture form with `.field-error` & `aria-live="polite"`
- footer: secondary links (About, Craft, Journal, Contact, Privacy, Terms), Material Symbol social icons, copyright

## DO / DONT
- do: use Tailwind CDN + `@layer` token bridge; keep radii small (`2-8px`) for ornate angular feel; mark decorative filigree SVGs `aria-hidden="true"`; add `0.5-1px` gold dividers
- dont: use large pill radii on cards; use inline SVGs for functional UI icons; use `#ffffff`; mix class naming conventions

# THEME: COLONY (Ant Colony Toy)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: playful, youth-oriented, tactile earth-and-moss toy aesthetic
- brand: COLONY (ant colony toy); playful English copy

## TOKENS
- light: `--primary:#2a1f14`; `--bg-primary:#f2e6d0`; `--bg-secondary:#e8dcc8`; `--text-primary:#2a1f14`; `--text-secondary:#a08c6e`; `--text-success:#6a8a4a`; `--text-error:#b3403a`; `--border-default:#a08c6e`; `--accent:#8aae64`; pairing: light surfaces (`#f2e6d0`, `#e8dcc8`) + `#2a1f14` text; dark surfaces (`#2a1f14`) + `#e8dcc8` text
- dark: `--bg-primary:#1a130c`; `--bg-secondary:#241a10`; `--text-primary:#e8dcc8`; `--text-secondary:#a08c6e`; `--primary:#f2e6d0`
- shape: `--radius-sm:8px`; `--radius-md:16px`; `--radius-lg:28px` (generous rounded corners on cards/buttons); `--shadow-sm`; `--shadow-md`; `--spacing-gap:1.5rem`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:10`; `--z-modal:100`; `--z-toast:200`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Fredoka` (`--font-heading`, playful toy display) + `Inter` (`--font-base`)
- scale: mobile-first fluid headings and body
- icons: Google Material Symbols only (ant-themed logo icon, sun/moon theme toggle, feature/step/checkmark/social icons)

## COMPONENT OVERRIDES
- btn: generous `--radius-lg` corners, min 44x44px; hover brightness/shadow shift; active `scale(0.97)`; danger uses `--text-error` in both themes
- card: `--bg-secondary`, subtle border, `--radius-lg` / tokenized radius, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`
- other: native `<details>`/`<summary>` FAQ accordion with CSS `max-height`/grid-row transition + icon rotation

## SECTIONS
- header: sticky; "COLONY" logo + ant-themed Material Symbol, nav links, sun/moon toggle, CTA button
- hero: playful headline (e.g. "Watch a tiny world dig itself."), subheadline, primary + secondary CTA, CSS-only decorative ant/tunnel motif (`border-radius`, `transform`), no images required
- features: 3 cards (e.g. "Living Tunnels", "Real Ants, Real Behavior", "Kid-Safe Design") with Google Icon, title, copy
- how_it_works: 3 numbered steps connected by CSS pseudo-element dotted lines + Google Icons
- testimonials: 2-3 quote cards with name, role, quote
- pricing: 3 tiers (Starter Colony / Classic Colony / Mega Colony); middle tier highlighted as "Most Popular" with distinct border/bg; price, checkmark icon list, CTA
- faq: native `<details>`/`<summary>` accordion with CSS open/close transition
- cta: full-width dark panel (`#2a1f14` bg, light text) with headline + button
- footer: logo, secondary link groups (Product, Support, Company), Google Icon social links, copyright

## DO / DONT
- do: Tailwind CSS (CDN or build) mapped to CSS variables; Flexbox layout collapsing below ~768px; single naming convention (BEM or fixed utility set); `script.js` strictly for theme toggle + persistence only (FAQ uses native `<details>`); wrap animations in `@media (prefers-reduced-motion: no-preference)`; `aria-live="polite"` for theme toggle announcement
- dont: extra behavioral JS beyond theme toggle; inline SVGs or local icon files; unrequested image placeholders; mixing naming conventions

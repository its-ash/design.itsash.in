# THEME: Tactile 3D Neumorphism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s modern / skeuomorphic revival; inflated, puffy, glossy, extruded soft-UI elements pressed out of the page background inviting a "squish" on press; pastel palette, multi-layer shadows, glossy top-edge highlights, large radii (20-30px), 200ms transitions.
- brand: Invent warm, playful squishy productivity/planning product (e.g., "Puff"); English copy only; pure custom CSS engine in `style.css` (Tailwind CDN permitted for layout utilities only); reusable `.btn`, `.card`, `.input-group`, `.neu-raised`, `.neu-inset`; BEM throughout.

## TOKENS
- light: Canonical showcase in `:root` (`color-scheme:light`): `--bg-primary:#F0F0F3` (Cloud White); `--bg-secondary:#E8E0F0` (Soft Lavender); `--bg-tertiary:#E8F5E9` (Mint Cream); `--surface-near-white:#FEFEFE` (never `#ffffff`); `--primary:#CE93D8` (Lilac); `--secondary:#F8BBD0` (Bubblegum Pink); `--accent:#B3C7E6` (Sky Periwinkle); `--accent-warm:#FFDAB9` (Soft Peach); `--text-primary:#453C56`; `--text-secondary:#5F5872`; `--text-on-brand:#322B40` (constant across themes on pastel gradient buttons); `--text-success:#2E7D32`; `--text-error:#C62828`; `--border-default:rgba(69,60,86,0.14)`; `--border-success:#2E7D32`; `--border-error:#C62828`; `--neu-highlight:rgba(255,255,255,0.85)`; `--neu-shade:rgba(163,158,186,0.42)`; `--gloss:rgba(255,255,255,0.60)`; `--inner-glow:rgba(255,255,255,0.35)`.
- dark: Mandatory `.dark` + `@media (prefers-color-scheme: dark) { :root:not(.light):not(.dark) }` (`color-scheme:dark`), recalibrated shadows (never simple inversion): `--bg-primary:#2B2733`; `--bg-secondary:#332E3D`; `--bg-tertiary:#2E3A31`; `--text-primary:#F0ECF6`; `--text-secondary:#B9B2C7`; `--text-success:#81C784`; `--text-error:#EF9A9A`; `--primary:#D8AEE6`; `--accent:#9FB4DC`; `--neu-highlight:rgba(255,255,255,0.07)`; `--neu-shade:rgba(0,0,0,0.45)`; `--gloss:rgba(255,255,255,0.08)`; `--inner-glow:rgba(206,147,216,0.10)`; matching borders; brand button gradients remain pastel with `--text-on-brand`.
- shape: `--radius-sm:16px`; `--radius-md:24px`; `--radius-lg:32px` (20-30px range for inflated elements); `--neu-raised:-8px -8px 20px var(--neu-highlight), 8px 8px 20px var(--neu-shade), inset 0 2px 4px var(--gloss)`; `--neu-raised-hover:-10px -10px 24px var(--neu-highlight), 10px 10px 26px var(--neu-shade), inset 0 2px 4px var(--gloss)`; `--neu-pressed:inset 6px 6px 14px var(--neu-shade), inset -6px -6px 14px var(--neu-highlight)`; `--neu-inset:inset 4px 4px 10px var(--neu-shade), inset -4px -4px 10px var(--neu-highlight)`; `--shadow-sm:0 2px 8px rgba(69,60,86,0.10)`; `--shadow-md:0 10px 28px rgba(69,60,86,0.16)`; `--spacing-gap:1.5rem`; `--z-header:50`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`.
- motion: `--transition-fast:120ms ease`; `--transition-normal:200ms ease`; `--ease-standard:ease`; squish on `:active` (`var(--neu-pressed)` + `scale(0.97)`); transforms, float, shimmer, smooth scroll, and accordion motion gated by `@media (prefers-reduced-motion: no-preference)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `Baloo 2` (500;700;800, `--font-display`, fallback `'Nunito', sans-serif`) for puffy headings; `Nunito` (400;600;700;800, `--font-base`, sans-serif) for body.
- scale: Fluid `clamp()` type and spacing; `scroll-margin-top` on sections for sticky header clearance.
- icons: Google Material Symbols Rounded (`opsz,wght,FILL,GRAD@20..48,300..700,0..1,0`); `font-variation-settings:'FILL' 1` for filled stars/checks (`light_mode`, `dark_mode`, `menu`, `close`, `star`, `touch_app`, `auto_awesome`, `bolt`, `check`, `check_circle`, `error`, `expand_more`, `progress`).

## COMPONENT OVERRIDES
- btn: Raised convex recipe (`linear-gradient(135deg, lighter, base)` + `--neu-raised` + glossy top edge); `.btn--primary` Bubblegum-to-Lilac gradient + `--text-on-brand` + `::before` sheen (`linear-gradient(180deg, rgba(255,255,255,0.5), transparent 45%)`) + `inset 0 0 24px var(--inner-glow)`; `.btn--ghost` surface-colored raised; `.btn--danger` `#D32F2F` to `#C62828` gradient with white text (distinct in both themes); hover `var(--neu-raised-hover)` + `translateY(-1px)`; focus `:focus-visible` `outline:3px solid var(--primary); outline-offset:3px`; active `scale(0.97)` + `var(--neu-pressed)`; disabled `opacity:0.5; filter:grayscale(0.6)`.
- card: Raised recipe, `--bg-secondary` or pastel gradient, `--radius-lg`, `inset 0 0 24px var(--inner-glow)`, `::before` top sheen; interactive hover `translateY(-2px)` + `var(--neu-raised-hover)`; focus-within `border-color:var(--primary)`; `.skeleton` shimmer sweep; empty state puffy Material icon in raised squircle.
- other: `.input` inset well (`var(--neu-inset)`) + mandatory 1px `var(--border-default)` border + `--radius-md` + min-height 48px; FAQ `<button aria-expanded>` + `role="region"` (200ms height transition, first item open by default); `.js-enabled` class gated before applying IntersectionObserver scroll-reveal styles.

## SECTIONS
- header: Floating sticky neumorphic bar (`--z-header`); raised squircle Material icon + wordmark, links (Features, How It Works, Pricing, FAQ), theme toggle (`light_mode`/`dark_mode`), `.btn--primary` "Get Started"; mobile `menu` dropdown (`--z-dropdown`).
- hero: 2-col flex (<768px stack); left raised pill badge, `<h1>` in `Baloo 2`, subhead, `.btn--primary` "Start free" + `.btn--ghost` "See how it works", social proof (3 overlapping puffy gradient squircle initial-avatars + 5 filled `star` icons + rating text with `aria-label`); right CSS-only floating raised shapes / mock app card with float animation.
- features: `<h2>` + subhead; 3 equal-height `.card`s with raised icon squircle (`touch_app`, `auto_awesome`, `bolt`), `<h3>`, copy.
- how_it_works: 3 steps with raised numbered badges (`01`-`03`), icon, title, copy; dashed connector on desktop, hidden on mobile.
- testimonials: 3 `.card`s with filled `star` row (`aria-label` "Rated 5 out of 5"), quote, gradient squircle initial-avatar + name + role.
- pricing: Segmented billing toggle (inset track + raised thumb, Monthly/Yearly `aria-pressed`, "Save 20%" chip) flashing `.skeleton` shimmer ~300ms on price swap + `aria-live`; 3 tiers: Free, Pro (featured: stronger elevation, raised "Most popular" badge, `.btn--primary`), Team (`.btn--ghost`); filled `check` icons.
- faq: 5-6 items (`<button aria-expanded>` + `expand_more`), first item open by default.
- cta: Large raised panel (pastel gradient + gloss + inner glow), headline, subcopy, email `.input-group` + `.btn--primary` (~1s loading -> "You're in!" + `check_circle`).
- footer: Brand block (logo + blurb), 3-4 link groups (Product, Company, Resources, Legal), Material Symbol social row, copyright.

## DO / DONT
- do: Keep `--text-on-brand:#322B40` on pastel gradient buttons in both themes; pair every neumorphic state with color/icon/ARIA, 3px `--primary` `:focus-visible` ring, and 1px border on inset inputs; recalibrate dark neumorphic shadows instead of inverting; gate scroll-reveal on `.js-enabled`.
- dont: Place white text on pastel surfaces; communicate state by shadow alone; use `#ffffff` in light mode (`#FEFEFE` only); use external images or inline SVGs.

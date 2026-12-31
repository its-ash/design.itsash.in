# THEME: Google Sans Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Branded geometric-humanist Google aesthetic; rounded, geometric, friendly, modern, big-tech, contemporary web; category: Typography-Driven (type is the only visual device: no photography, illustrations, raster images, or avatars)
- brand: Invent one coherent typography/type-design toolkit (suggested name: "Typescale"); real, specific English copy throughout, no lorem ipsum

## TOKENS
- light: `--primary:#737574` (display-size text >=24px regular / >=18.5px bold only, 4.4:1 clears 3:1 large-text AA); `--primary-strong:#5F6368` (interactive gray: buttons, links, focus rings); `--on-primary:#F6F9F8`; `--secondary:#F6F9F8`; `--bg-primary:#F6F9F8` (tinted, never `#ffffff`); `--bg-secondary:#fefefe`; `--text-primary:#202124`; `--text-secondary:#5F6368`; `--text-success:#188038`; `--text-error:#D93025`; `--border-default:#DADCE0`; `--border-error:#D93025`; `--border-success:#188038`
- dark: Under `@media (prefers-color-scheme: dark)` and `html.dark` (class wins; `localStorage` key `theme`; deferred `script.js`, zero inline boot script): `--primary:#E8EAED`; `--primary-strong:#F6F9F8`; `--on-primary:#202124`; `--secondary:#202124`; `--bg-primary:#131415`; `--bg-secondary:#202124`; `--text-primary:#F6F9F8`; `--text-secondary:#9AA0A6`; `--text-success:#81C995`; `--text-error:#F28B82`; `--border-default:#3C4043`; `--border-error:#F28B82`; `--border-success:#81C995`; deeper shadows
- shape: `--radius-sm:8px`; `--radius-md:16px`; `--radius-lg:24px`; `--radius-pill:999px`; `--shadow-sm:0 1px 2px rgba(32,33,36,.08), 0 1px 3px rgba(32,33,36,.06)`; `--shadow-md:0 4px 12px rgba(32,33,36,.12), 0 1px 4px rgba(32,33,36,.08)`; `--spacing-gap:1.5rem`
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.2, 0, 0, 1)`; `--z-header:900`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`; staggered CSS-only hero line reveal on load (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Google Sans', 'DM Sans', sans-serif`; load **DM Sans** (400, 500, 700) from Google Fonts (Google Sans is proprietary; keep `'Google Sans'` first as progressive enhancement)
- scale: `--tracking-display:-0.03em`; `--leading-display:0.9`; `--leading-body:1.6`; `h1` `clamp(2.75rem, 7vw, 6rem)`, 700, `-0.03em`, `line-height:0.9`, `--primary`, strictly left-aligned, max-width ~16ch; `h2` `-0.03em`, `line-height:1.05`, strictly left-aligned; CTA `h2` `clamp(2.25rem, 5vw, 4rem)`, `line-height:1.0`; never apply 0.9 leading to body or list text
- icons: Google Material Symbols Rounded (`FILL 0`, weight 400, opsz 24 via `font-variation-settings`); `dark_mode`/`light_mode` (toggle), `menu`, `arrow_forward` (steps), `check` (pricing), `add` (FAQ, rotates 45deg to x), `check_circle`/`error` (validation), `close` (modal); zero inline SVGs, local files, or emojis

## COMPONENT OVERRIDES
- btn: `--radius-pill`, weight 500; `.btn--primary` (`--primary-strong` fill, `--on-primary` text); `.btn--secondary` (1px `--border-default`, hover fill `--secondary`); `.btn--ghost` (`--primary-strong` text); focus-visible double ring `box-shadow:0 0 0 2px var(--bg-primary), 0 0 0 4px var(--primary-strong)`; `.btn--danger` theme-safe
- card: `.card` `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`, padding 1.75rem, gap 1rem; `.card--interactive` (pricing) hover `translateY(-2px)` + `--shadow-md` + `--primary-strong` border; `.card--featured` 2px `--primary-strong` border, `--shadow-md`, "Most popular" pill badge; `.skeleton` shimmer (`--radius-md`) & `.empty-state` (48px icon)
- other: Custom CSS organized with native `@layer` (`tokens -> base -> layout -> components -> utilities`, BEM naming, Tailwind-style token utility names permitted); `.input-group__error` reserved `min-height` to prevent shift; pricing confirmation modal (`max-width:28rem`, `--radius-lg`, scale `0.97->1`, states: opening/open/loading "Processing..."/success `check_circle` + "Done"/error + retry/closing); toast (`--z-toast`, 4s auto-dismiss, close button); single-open FAQ accordion (`grid-template-rows:0fr->1fr`)

## SECTIONS
- header: Sticky (`--z-header`), `--bg-primary` + `--border-default` bottom; text-only wordmark (700, `-0.03em`); anchor nav (Features, How It Works, Pricing, FAQ) with `--primary-strong` underline-grow hover/focus; theme toggle (44x44 box); <768px collapses to `menu` dropdown (`--z-dropdown`, `--bg-secondary`, `--shadow-md`)
- hero: Solid `--bg-primary`, vertically centered; oversized left-aligned `h1` (~50% scale) as artwork + optional oversized low-opacity (`6-8%`, `aria-hidden`) decorative word; subhead `--text-secondary` (~44ch, `1.6` leading); `.btn--primary` + `.btn--ghost`
- features: Left-aligned `h2` + intro; 1->3 columns (>=1024px); 3 static cards (no hover transform) each with Material Symbol Rounded in 48px tinted circle, `h3` (1.25rem, 500), body `--text-secondary`
- how_it_works: Semantic `<ol>` of 3 steps; giant numerals `01 / 02 / 03` (`clamp(3rem, 6vw, 5rem)`, 700, `-0.03em`, `--primary`) as visual + title + copy; 3 columns joined by `arrow_forward` (`aria-hidden`) on desktop, stacked on mobile
- testimonials: 3 quote cards; oversized `"` glyph (`~4rem`, `--primary`, `aria-hidden`), quote `--text-primary`, attribution with 40px monogram circle (`--primary-strong` fill, `--on-primary` initials) + name (500) + role (`--text-secondary`, 0.875rem)
- pricing: 3 tier cards (middle `.card--featured`), display numerals (2.5-3rem, 700, `-0.03em`) + "/month", `check` icons in `--text-success` (`align-items:flex-start` on multi-line items), static monthly pricing (no billing toggle); all CTAs open plan-confirmation modal
- faq: Left-aligned `h2` + 5-6 item single-open ARIA accordion; `--border-default` dividers, hover fill `--secondary`, `add` icon rotating 45deg
- cta: `h2` (`clamp(2.25rem, 5vw, 4rem)`, `-0.03em`, `line-height:1.0`), email `.input-group` (row >=640px) + loading/success/error + toast
- footer: `--bg-secondary`, top border; wordmark + tagline; 3-4 secondary link groups (Product, Resources, Company, Legal) in 2->4 column grid; bottom copyright row

## DO / DONT
- do: Restrict `#737574` (`--primary`) to display-size text (>=24px regular / >=18.5px bold) in light mode; strictly left-align all display/heading text; verify 320px/768px/1024px/1440px viewports
- dont: Never use `#ffffff` (use `#fefefe`); never add inline boot scripts, photography, illustrations, avatars, billing toggles, or hover transforms on static feature cards

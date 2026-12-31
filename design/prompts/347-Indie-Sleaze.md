# THEME: Indie Sleaze
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Late-2000s hipster/blog-house party aesthetic (2006-2012, revived 2021); harsh on-camera flash photography, film grain, crooked taped-collage layouts, neon-on-black grit, deliberately lo-fi; ironic, hedonistic, confident tone in English (source spec translated from Portuguese).
- brand: **FLASHBANG** ("the party photoblog, reborn"), fictional nightlife photo-sharing app; winks at party photoblogs, flash photography, and late-2000s fashion/social culture without naming real brands.

## TOKENS
- light: `.light` on `<html>` + `@media (prefers-color-scheme: light)` "overexposed drugstore print" variant; `--bg-primary: #fefefe` (never `#ffffff`); `--bg-secondary: #f2f0ea`; `--bg-tertiary: #e9e5dd`; `--text-primary: #141414`; `--text-secondary: #57524b`; `--border-default: #c9c3b8`; darkened `--primary: #c4006e` for text usage; `--secondary: #ccff00` NEVER used as small-text color on light backgrounds (chip/highlight bg with black text only); reduce grain opacity to ~0.25; validate AA and adjust pink/green if needed; `localStorage` key `indie-sleaze-theme`.
- dark: Default theme on `:root`; `--bg-primary: #0c0c0c`; `--bg-secondary: #161616`; `--bg-tertiary: #1f1f1f`; `--text-primary: #f5f5f2`; `--text-secondary: #b8b3ad`; `--primary: #ff2d9c` (hot pink neon); `--secondary: #ccff00` (acid green accent); `--flash: #ffffff` (blown-out flash white); `--border-default: #3a3a3a`; `--text-success: #ccff00`; `--text-error: #ff5252` (distinct from brand pink); `--border-success: #ccff00`; `--border-error: #ff5252`.
- shape: `--radius-sm: 1px`; `--radius-md: 2px`; `--radius-lg: 3px`; `--radius-pill: 999px`; `--shadow-sm: 0 0 0 1px rgba(255,255,255,0.08), 0 2px 10px rgba(0,0,0,0.6)`; `--shadow-md: 0 0 24px rgba(255,255,255,0.14), 0 8px 24px rgba(0,0,0,0.7)`; `--shadow-lg: 0 0 40px rgba(255,255,255,0.18), 0 16px 40px rgba(0,0,0,0.75)`; `--spacing-gap: 1rem`; `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`; `--collage-tilt: rotate(-1.5deg)`; `--collage-tilt-alt: rotate(1deg)`; `--flash-grain: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='140' height='140'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='3'/><feColorMatrix type='saturate' values='0'/></filter><rect width='100%25' height='100%25' filter='url(%23n)' opacity='0.5'/></svg>")`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.3, 0, 0.4, 1)`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; `prefers-reduced-motion` disables marquee, tilts, transforms, shimmer, smooth scroll.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Anton', 'Impact', 'Arial Black', sans-serif`; `--font-sans: 'Archivo', 'Helvetica Neue', Arial, sans-serif`; `--font-mono: 'Space Mono', 'Courier New', ui-monospace, monospace` (Google Fonts via `<link>`, system stacks fallback only).
- scale: Fluid `clamp()` display scale; uppercase Anton headlines with tight tracking; Space Mono for timestamps, captions, kickers, numbering (`01 / 02 / 03`, `Q.01`).
- icons: Google Material Symbols Outlined (`<span class="material-symbols-outlined">`); glyphs: `dark_mode`, `light_mode`, `menu`, `close`, `progress`, `check`, `expand_more`.

## COMPONENT OVERRIDES
- btn: Plain custom CSS (no Tailwind/CSS-in-JS); uppercase `--font-display`, grain bg, `1px` `--border-default`, `--shadow-sm`, `transform: var(--collage-tilt-alt)`; hover straightens (`rotate(0deg) translateY(-1px)`) + `--shadow-md`; `:focus-visible` `outline: 2px solid var(--secondary); outline-offset: 2px`; active `rotate(0deg) translateY(0)` + `--shadow-sm`; `.btn--primary`, `.btn--ghost`, `.btn--danger` (`--text-error`/`--border-error`), `.btn--loading` (`progress` icon/spinner).
- card: `--bg-secondary` + `--flash-grain`, `1px` `--border-default`, `--radius-md`, `--shadow-md`, `transform: var(--collage-tilt)` (alternating siblings `--collage-tilt-alt`); hover `rotate(0deg) translateY(-2px)` + `--shadow-lg`; `:focus-within` border shifts to `--primary`.
- other: `.input` focus ring `box-shadow: 0 0 0 3px rgba(255,45,156,0.3)`; `.modal` signup dialog for Pricing CTAs (email input + submit, grainy dark backdrop, `close` icon, focus trap); FAQ accordion (`expand_more` 180deg rotation); `.toast` with colored edge + icon + text; `--flash-grain` applied via CSS pseudo-elements on `body`, `.nav`, `.card`, `.btn`, polaroids.

## SECTIONS
- header: Sticky `.nav` with grain; FLASHBANG display wordmark; links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, primary CTA; mobile `menu` dropdown (`--z-dropdown`).
- hero: Acid-green `.badge` ("EST. 2008 · REVIVED 2021"); giant uppercase `<h1>` with CSS acid-green highlighter sweep behind one display word; `--text-secondary` subcopy; `.btn--primary` + `.btn--ghost`; mono caption ("shot on a point-and-shoot, 1:47 AM"); radial `--flash` blowout glow + grain; CSS-animated bottom marquee ticker (phrases like "ONE MORE SONG", "EVERYONE'S A DJ", "NO CAMERA, NO ENTRY", "SEE YOU AT 2 AM"; duplicate loop `aria-hidden="true"`).
- features: 3 `.card`s; mono kicker + display `<h2>`; Material Symbol in flash-halo chip, `<h3>`, copy, mono tag; alternating tilts.
- how_it_works: 3 steps with mono `01 / 02 / 03`, display titles, short copy; 3-column desktop flex row, single column mobile joined by dashed cut-tape CSS connector.
- testimonials: 3-4 polaroid cards; light frame, thick bottom caption area, alternating tilts, grain; Space Mono caption (name, handle, timestamp); seeded `https://picsum.photos` images with descriptive `alt` (or CSS gradient + grain placeholder); horizontal scroll-snap on mobile, wrapped flex row on desktop.
- pricing: 3 `.card` tiers; middle tier featured with `.badge` "MOST WANTED", opposite tilt, `--shadow-lg`, `.btn--primary`; big display prices + mono suffix, feature lists with `check`; every tier CTA opens signup modal.
- faq: 5-6 ironic-but-informative accordion items with mono numbering (`Q.01`...).
- cta: Full-width flash-blowout glow; display headline; email `.input-group`; submit runs loading -> success state + toast.
- footer: Flex columns: brand blurb, link groups (Product, Company, Legal), social links as text or generic Material Symbols with `aria-label`; mono copyright with ironic sign-off.

## DO / DONT
- do: Build grain, tilts, flash glows, highlighter sweeps, and dashed tape connectors strictly via CSS pseudo-elements/gradients; keep required BEM primitives (`.btn`, `.btn--primary`, `.btn--ghost`, `.btn--danger`, `.card`, `.input`, `.badge`, `.nav`, `.section`, `.container`).
- dont: Never name real brands; never use `#ffffff` as light-mode bg; never use `--secondary` (`#ccff00`) as small-text color on light backgrounds; never mix brand pink (`#ff2d9c`) with error red (`#ff5252`); never use raw inline SVGs (except `--flash-grain`) or extra empty DOM nodes for decor.

# THEME: Maximalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: "more is more" (2018-present, Gucci editorial / 2020s portfolio-agency mood); dense layering, clashing color & pattern, big expressive type, many focal points, ornament, texture, collage, saturation, joyful visual overload over clean semantic HTML
- brand: fictional Art & Illustration studio / art-print shop (prints, commissions, workshops); English copy; pure CSS decoration only (no external images, no inline SVGs)

## TOKENS
- dark: default in `:root`; `--color-bg:#14002e` (`--bg-primary`), `--color-surface:#2a0a52` (`--bg-secondary`), `--color-text:#fff6d5` (`--text-primary`), `--color-text-muted:#f2c9ff` (`--text-secondary`), `--color-primary:#ff007a` (`--primary`), `--color-accent:#ffd400` (`--secondary`), `--color-lime:#aaff00`, `--color-cyan:#00e5ff`, `--color-orange:#ff6a00`, `--clash:linear-gradient(135deg,#ff007a,#ffd400,#00e5ff)`; feedback `--text-success:#aaff00`, `--text-error:#ff4d6d`, `--border-default`, `--border-error`, `--border-success`
- light: `html.light` (plus `prefers-color-scheme:light` first-visit fallback); cream `#fff6d5` bg paired with `#14002e` text; darker AA-compliant feedback tokens; saturated `#ffd400`/`#aaff00`/`#00e5ff` only on large display type, ornament, borders, shadows, or bg behind `#111` text (never small body text on light); near-white `#fefefe` only if needed, never `#ffffff`
- shape: `--radius-sm:6px`, `--radius-md:16px`, `--radius-lg:28px`, `--radius-pill:999px`; `--shadow-pop:8px 8px 0 #ffd400,16px 16px 0 #ff007a`, `--shadow-glow:0 0 24px rgba(255,0,122,0.6)`, plus subtle `--shadow-sm`, `--shadow-md`; spacing `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px` (`--spacing-gap`), `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--ease-standard:cubic-bezier(0.34,1.56,0.64,1)`, `--transition-fast:120ms var(--ease-standard)`, `--transition-normal:260ms var(--ease-standard)`; optional IntersectionObserver scroll-reveal progressive enhancement (all content visible without JS); reduced-motion disables transforms, shimmer, parallax, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Rubik Mono One','Fraunces',serif`, `--font-sans:'Fraunces','Poppins',system-ui,sans-serif` (`--font-base`, incl. italic & optical sizing), `--font-mono:'Space Mono',monospace`
- scale: `--text-xs:.8rem`, `--text-sm:1rem`, `--text-base:1.15rem` (body min), `--text-lg:1.5rem`, `--text-xl:2.1rem`, `--text-2xl:3rem`, `--text-3xl:4.2rem`, `--text-4xl:6rem`, `--text-5xl:8.5rem`; fluid `clamp()` display headlines up to `--text-5xl`; breakpoints `~480/768/1024px`
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded" aria-hidden="true">`); `dark_mode`, `light_mode`, `expand_more`, `star`, `check`; no inline SVG, local files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `#111` text on saturated bg; `:hover` maximalist shift (growing `--shadow-pop` + `translateY(-2px)` or brightness); `:focus-visible` `--color-accent` outline; `.is-loading`, `.is-success`, `.is-error`, define `.btn--danger` (distinct in both themes)
- card: `:hover` elevation shift and/or `translateY(-2px)` with optional playful `rotate(-1deg)`; `:focus-within` accent border; `.card__body` `align-items:flex-start` comment-documented exception; `.skeleton` shimmer & `.empty-state`
- other: `.nav`, `.badge` (`#111` text on bright fill), `.input-group` + `.input`, CSS `grid-template-rows:0fr->1fr` FAQ accordion, optional lightbox dialog (`role="dialog"`), `--z-toast` auto-dismiss toasts; token-driven custom CSS only (no Tailwind)

## SECTIONS
- header: sticky, display wordmark, anchor links, theme toggle (`"Switch to light theme"`/`"Switch to dark theme"`), mobile disclosure panel (`--z-dropdown`)
- hero: layered CSS-only collage backdrop (`aria-hidden="true"`, gradients/blend-modes/pseudo-elements/repeating patterns), oversized fluid `clamp()` display `h1` up to `--text-5xl`, badge, subheadline, primary + secondary CTA
- features: 3 cards with Material icon, title, description; rotate clashing accents (`--color-primary`, `--color-accent`, `--color-lime`, `--color-cyan`, `--color-orange`) across cards
- how_it_works: 3 steps with oversized clash-gradient numerals (`background-clip:text`), title, text; horizontal desktop -> vertical stack mobile
- testimonials: 3 quote cards, clash-gradient circular initials avatars, names, roles, accessible Material `star` ratings
- pricing: 3 tiers; middle tier featured (`"Most Popular"` badge, accent border, `--shadow-pop`, elevated); `check` icon feature lists + CTAs
- faq: 5 Q&As, CSS-animated accordion
- cta: high-energy band with `--clash` gradient/pattern bg, big display headline, newsletter `.input-group` (blur + submit validation, inline `.is-success`/`.is-error` + toast)
- footer: secondary link groups (Explore, Company, Support, Follow), copyright, visible hover/focus states

## DO / DONT
- do: build all collage, patterns, glows, and offset shadows in pure CSS; enforce `#111` text on bright saturated fills; keep markup semantic underneath visual density
- dont: use external images, inline SVG, or Tailwind; put `--color-accent`/`--color-lime`/`--color-cyan` as small body text on light backgrounds; use `#ffffff`

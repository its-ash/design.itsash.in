# THEME: Grove
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Mid-Century Modern organic/sustainability aesthetic; forest green, rust accent, Playfair serif; classical, patient, restrained; generous whitespace, typography-led, alternating deep-forest and warm-cream full-bleed sections
- brand: "Grove" ("Grown slowly. Made to last."); `localStorage` key `grove-theme`; clean hand-authored custom CSS ONLY (NO build step, NO Tailwind/framework CDN); BEM exclusively

## TOKENS
- light: `--primary:#192b1b`, `--secondary:#c8524a`, `--accent:#c8524a`, `--accent-soft:#C4703C`, `--accent-text:#a8443c` (small-text-safe rust on cream), `--bg-primary:#e8e4d6`, `--bg-secondary:#fefefe`, `--text-primary:#192b1b`, `--text-secondary:#4f5d4a`, `--text-success:#2e6b3f`, `--text-error:#a83226`, `--border-default:rgba(25,43,27,0.18)`, `--border-success:#2e6b3f`, `--border-error:#a83226`; section rhythm: `--section-forest-bg:#192b1b`, `--section-forest-fg:#d4cfbf`, `--section-forest-card:#1e3221`, `--forest-display:#F5F0E0`, `--section-cream-bg:#e8e4d6`, `--section-cream-fg:#192b1b`, `--section-cream-card:#fefefe`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` scoped to `:root:not(.light)`; `--bg-primary:#192b1b`, `--bg-secondary:#1e3221`, `--text-primary:#d4cfbf`, `--text-secondary:#a3a893`, `--accent:#C4703C`, `--accent-soft:#d98a63`, `--accent-text:#d98a63`, `--text-success:#7fbf8e`, `--text-error:#e08c7f`, `--border-default:rgba(212,207,191,0.2)`, `--border-success:#7fbf8e`, `--border-error:#e08c7f`; cream sections invert: `--section-cream-bg:#1e3221`, `--section-cream-fg:#d4cfbf`, `--section-cream-card:#16281a` (forest stays `#192b1b` so alternating rhythm persists; `--section-forest-*` unchanged; footer `#1e3221` constant)
- shape: `--radius-sm:4px`, `--radius-md:8px`, `--radius-lg:14px`; `--shadow-sm:0 1px 3px rgba(20,30,18,0.12)`, `--shadow-md:0 8px 24px rgba(20,30,18,0.18)` (warm-tinted, never colored glows); `--spacing-gap:1.5rem`; `body { border-top:2px solid var(--accent); }` (both themes); `2px x 3rem` rust rule under every H2; `section { scroll-margin-top:5rem; }`; `--z-header:40`, `--z-dropdown:100`, `--z-modal:1000`, `--z-toast:1100`
- motion: `--transition-fast:150ms`, `--transition-normal:200ms` (Grove signature), `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; hover `opacity:0.8` over `200ms`; `prefers-reduced-motion` disables transforms, rotations, smooth scroll, keeps `<=200ms` opacity fades only

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` only: `--font-display:'Playfair Display', Georgia, serif` (600, 700, italic 400; hero H1, H2s, card/step/tier titles, quotes, FAQ questions, footer wordmark); `--font-base:'Inter', system-ui, sans-serif` (400, 500, 600; body, nav, buttons, forms)
- scale: H1 `clamp(2.75rem, 6vw, 4.5rem)` / `1.1` in `#F5F0E0`; H2 `clamp(2rem, 4vw, 3rem)` / `1.15`; H3 `1.375rem`; eyebrows Inter 600 `0.75rem` uppercase `letter-spacing:0.14em` rust; body `1rem-1.125rem` / `1.7`
- icons: Google Material Symbols Rounded via `<link>`: `eco`, `spa`, `recycling`, `check`, `expand_more`, `close`, `menu`, `dark_mode`, `light_mode`, `progress_activity`, `check_circle`, `error`, `arrow_upward`, `format_quote`

## COMPONENT OVERRIDES
- btn: Inter 600; `.btn-primary` rust fill + cream text (darken rust fill if `<3:1` large-text contrast fails); `.btn-outline` 2px cream border on forest / deep-green on cream; `.btn-ghost`; `.btn-danger` (`--text-error`/`--border-error`, distinct in both themes); hover `opacity:0.8` (200ms) + subtle shadow; focus-visible `2px solid var(--accent)`, offset `3px`; active `scale(0.97)`; `.is-loading` rotating `progress_activity`
- card: `--radius-md`, `--border-default`, `--shadow-sm`, section card token bg, top-aligned content (documented flex exception); hover `translateY(-2px)` + `--shadow-md` (200ms); focus-within border `--accent`; NO skeleton or empty states
- other: `.input-group` focus `2px` rust ring, valid `--border-success` + `check` icon, invalid `--border-error` + red text + `error` icon; ~800ms simulated submit; no modal required

## SECTIONS
- header: sticky constant forest (`--section-forest-bg` both themes, bottom hairline `rgba(212,207,191,0.12)`); Playfair "Grove" (cream), nav links (cream, rust underline hover/focus), theme toggle, compact rust `.btn` "Get started" -> `#pricing`; `<768px` `menu` button opens forest dropdown (`--z-dropdown`)
- hero: `#hero`, `.section-forest`, `min-height:min(90vh, 100%)`, centered flex col; rust eyebrow ("Grown, not manufactured"), Playfair H1 (`#F5F0E0`), cream subcopy (`~36rem`), primary rust CTA -> `#pricing` + outlined cream CTA -> `#features`; trust strip with 3 stats separated by rust hairlines ("100% organic materials · One tree planted per order · 4.9/5 from 2,400 growers")
- features: `#features`, `.section-cream`; eyebrow, Playfair H2, 2px rust rule, 1-line intro; 3 `.card`s (`--section-cream-card`, `2rem` pad), 32px rust Material icon, Playfair H3, sans body (`--text-secondary`)
- how_it_works: `#how-it-works`, `.section-forest`; 3 steps (row -> col), desktop rust hairline connector pseudo-element (vertical rust rule on mobile); oversized rust Playfair `01/02/03`, Playfair H3 (`#F5F0E0`), body (`#d4cfbf`); source -> craft -> regenerate narrative
- testimonials: `#testimonials`, `.section-cream`; 3 `<blockquote>`s (row -> col), non-interactive, separated by hairlines; rust `format_quote`, Playfair italic quote (`--section-cream-fg`), 600 name + `--text-secondary` role/company
- pricing: `#pricing`, `.section-forest`; eyebrow, H2, rust rule; 3 tier cards ("Sapling / Grove / Forest", 4-5 items with rust `check` icons); standard `--section-forest-card`; middle featured card ALWAYS `#e8e4d6` cream bg + deep-green text in BOTH themes, 2px rust top border, small rust pill "Most popular", `--shadow-md`, larger pad, `.btn-primary` (others `.btn-outline`); small print note below
- faq: `#faq`, `.section-cream`, max-width `~48rem`, 6 Q&As, `.section-cream-card`; full-width `<button>` with Playfair question + rust `expand_more` rotating 180deg (200ms); single-open preferred; `grid-template-rows:0fr->1fr` or `[hidden]`
- cta: `#cta`, `.section-forest`; rust eyebrow, Playfair H2 (`#F5F0E0`), subcopy, email form (`--section-forest-card` input, "Join the grove" rust submit, ~800ms loading -> swaps to `check_circle` confirmation via `aria-live="polite"`), ghost link "or explore pricing ->"
- footer: `.section-forest-alt` (`#1e3221` constant both themes, 2px rust top border); brand col (Playfair wordmark, 1-line mission, text social links) + 3 cols (Explore/Company/Support & Legal); bottom bar: copyright year Grove, "Grown slowly. Made to last.", back-to-top + `arrow_upward`

## DO / DONT
- do: enforce rust discipline (rules, highlights, icons, focus rings, eyebrows/labels, primary CTA fill only; `--accent-text` for small rust text on cream); keep `body` 2px rust top border & H2 `2px x 3rem` rust underlines; verify >=3:1 on primary CTA
- dont: use rust for body text or full-section bg floods; use neon, glassmorphism, decorative gradients, raster/photo images, external image deps, or Tailwind/build tools; fabricate skeleton/empty card UI

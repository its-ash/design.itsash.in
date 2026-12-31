# THEME: Chrome / Liquid Metal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro & Pop (1990s 3D chrome logos x 2020s Y2K chrome-typography revival); liquid metal, reflective mirror-metal surfaces, environment-map top-light gradients, cold silver/steel with thin rainbow edge; CSS-only visuals (layered radial/conic gradients, blurs, sheen animations)
- brand: coherent fictional product (suggested: `"MOLTEN"`, real-time liquid-metal 3D rendering engine for designers); coherent English copy; no lorem ipsum

## TOKENS
- light: default in `:root`; `--bg-primary` `#e9edf2` (cool steel, never `#ffffff`); `--bg-secondary` `#fefefe`; `--bg-tertiary` `#d7dce4`; `--text-primary` `#1c1e22`; `--text-secondary` `#454c57`; `--primary` `#525a66`; `--secondary`/`--accent` `#0284c7`; `--border-default` `#9aa1ab`; `--text-success`/`--border-success` `#15803d`; `--text-error`/`--border-error` `#dc2626`; `--text-on-chrome` `#1c1e22` (fixed in both themes); `--shadow-md` `0 6px 16px rgba(28,30,34,0.14)`
- dark: `html.dark` + `@media (prefers-color-scheme: dark)` fallback; `--bg-primary` `#1c1e22`; `--bg-secondary` `#2a2d33`; `--bg-tertiary` `#383c44`; `--text-primary` `#f1f3f5`; `--text-secondary` `#b7bec8`; `--primary` `#c7cdd6`; `--secondary`/`--accent` `#7dd3fc`; `--border-default` `#6b727e`; `--text-success`/`--border-success` `#4ade80`; `--text-error`/`--border-error` `#f87171`; `--text-on-chrome` `#1c1e22`; `--shadow-sm` `0 1px 2px rgba(0,0,0,0.5)`; `--shadow-md` `0 6px 16px rgba(0,0,0,0.5)`; `--shadow-lg` `0 14px 32px rgba(0,0,0,0.55)`
- shape: shared `--chrome-gradient` `linear-gradient(180deg, #f4f6f8 0%, #c7cdd6 18%, #6b727e 48%, #9aa1ab 62%, #eef1f4 100%)`; `--rainbow-edge` `linear-gradient(90deg, #ff8fab, #ffd97d, #7dd3fc, #b794f6)`; `--radius-sm` `4px`, `--radius-md` `8px`, `--radius-lg` `14px`, `--radius-pill` `999px`; `--space-1` `4px`, `--space-2` `8px`, `--space-3` `12px`, `--space-4` `16px`, `--space-6` `24px`, `--space-8` `32px`, `--space-12` `48px`, `--space-16` `64px`, `--space-24` `96px`, `--spacing-gap` `var(--space-6)`; `--z-dropdown` `1000`, `--z-modal` `1100`, `--z-toast` `1200`
- motion: `--transition-fast` `120ms`; `--transition-normal` `240ms`; `--ease-standard` `cubic-bezier(0.2, 0, 0, 1)`; `prefers-reduced-motion` disables transforms, sheen, shimmer, marquee, spinner motion

## TYPOGRAPHY & ICONS
- fonts: `'Archivo Black'` (display, `--font-display`), `'Archivo'` 400/500/700 (body, `--font-base`), `'Space Mono'` (eyebrow labels, step numerals, `--font-mono`); supersedes source `'Helvetica Neue'` stack
- scale: `--text-xs` `0.75rem`, `--text-sm` `0.875rem`, `--text-base` `1rem`, `--text-lg` `1.125rem`, `--text-xl` `1.375rem`, `--text-2xl` `1.75rem`, `--text-3xl` `2.25rem`, `--text-4xl` `3rem`, `--text-5xl` `4rem`; chrome display headlines via `background-clip: text` / `text-fill-color: transparent` with `@supports` solid `--text-primary` fallback
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded" aria-hidden="true">icon_name</span>`)

## COMPONENT OVERRIDES
- btn: `--radius-pill`, 700 weight, `--transition-fast`; `.btn--primary` (`--chrome-gradient`, 2px rainbow bottom edge via pseudo-element, `--text-on-chrome`), `.btn--secondary` (`--bg-tertiary`, `--text-primary`, `--border-default`), `.btn--danger` (error-tinted in both themes); hover `translateY(-1px)` + `--shadow-md`; focus `outline: 2px solid var(--secondary); outline-offset: 2px`; active `scale(0.97)` (overrides baseline `translateY(0)`)
- card: `--bg-secondary`, `--radius-lg`, `--shadow-md`, rainbow top edge via pseudo-element (to preserve rounded corners); hover `translateY(-2px)` + `--shadow-lg`; `:focus-within` `--secondary` border/glow; `.card--featured` chrome-gradient border via pseudo-element, `.badge` `"MOST POPULAR"`, subtle desktop scale-up; `.card--skeleton` + `.card--empty`
- other: Tailwind Play CDN for structural utilities only + `style.css` skinning (strict BEM: `.card__title`, `.btn--primary`, `.faq__item`); `.badge` (`--chrome-gradient`, `--text-on-chrome`, `--radius-pill`, `0.3em 0.8em` padding); `.input` focus uses `--secondary` border + `0 0 0 3px rgba(125,211,252,0.28)` ring; FAQ uses CSS `grid-template-rows: 0fr -> 1fr`; `<meta name="color-scheme" content="light dark">` + `localStorage` key `chrome-theme` applied first in `script.js`

## SECTIONS
- header: sticky `.nav` (`--bg-secondary`, 2px rainbow `border-image` bottom), chrome-type wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ) with rainbow hover underline, `.theme-toggle`, compact `.btn--primary`, mobile slide-down panel (`--z-dropdown`)
- hero: `.badge` eyebrow (e.g. `"V2.0 LIQUID ENGINE"`), chrome-gradient `h1` up to `--text-5xl` (`@supports` fallback), `--text-secondary` subhead, `.btn--primary` + `.btn--secondary`, CSS-only liquid-metal orb (radial/conic gradients, blurred specular highlight, slow sheen sweep, `aria-hidden="true"`)
- extra: optional retro marquee strip of chrome words between hero and features (`aria-hidden="true"`, disabled under reduced motion)
- features: 3 `.card`s (1 col <768px, 3 cols >=768px) with Material Symbol in chrome chip, `h3`, rainbow top edge (e.g. real-time reflections, material presets, one-click export)
- how_it_works: `<ol>` of 3 steps with chrome-gradient `01`/`02`/`03` number chips, connecting gradient line on desktop, vertical stack on mobile
- testimonials: 3 quote cards with quote icon, 5-star icon group (`aria-label`), CSS chrome-gradient avatar circle + initials, name, role
- pricing: 3 tiers (e.g. Free `$0`, Pro `$19/mo` `.card--featured`, Studio `$49/mo`), `check` icon feature lists, `.btn--primary` on featured / `.btn--secondary` on others
- faq: 5 `.faq__trigger` / `.faq__panel` items (`grid-template-rows: 0fr -> 1fr`, 180deg chevron)
- cta: full-width `--bg-tertiary` panel, chrome/rainbow border, `--radius-lg`, chrome-type `h2`, inline-on-desktop email capture form (>=800ms `.is-loading` -> `.is-success` + `aria-live`), privacy microcopy
- footer: brand column + 3 link groups (Product, Company, Resources), Material Symbol social icons (`aria-label`), bottom bar with year and tagline

## DO / DONT
- do: always use `--text-on-chrome` (`#1c1e22`) on `--chrome-gradient` surfaces in both themes; use pseudo-element or double-background technique for rainbow edges on rounded elements; validate contrast/chrome readability in both modes
- dont: use `border-image` on rounded cards (ignores `border-radius`); keep raw baseline `--color-*` names (rename to canonical `--bg-primary` etc.); use pure `#ffffff` or external/local image or SVG files

# THEME: Cluttercore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Playful & Youth; 2020s cozy maximalism; "more is more" decor with densely layered objects, books, trinkets, warm eclectic clutter, no empty space, lived-in collected comfort.
- brand: warm, cheeky, energetic, inviting English copy; zero lorem ipsum.

## TOKENS
- light: `--color-bg: #e8d9c0`; `--color-surface: #fff8ec` (never `#ffffff`); `--color-surface-strong: #f4e8d0`; `--color-border: #2b1d14`; `--color-text: #2b1d14`; `--color-text-muted: #5c4632`; `--color-primary: #b23a48`; `--color-accent: #d99a2b`; `--color-teal: #2f6f6a`; `--color-forest: #4c7a5e`; `--color-success: #4c7a5e`; `--color-error: #b23a48`; aliases `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--primary`, `--secondary`, `--border-default`, `--text-success`, `--text-error`, `--border-success`, `--border-error`; `--clutter-pattern: radial-gradient(circle, var(--color-primary) 1.5px, transparent 2px) 0 0/26px 26px, radial-gradient(circle, var(--color-teal) 1.5px, transparent 2px) 13px 13px/26px 26px, repeating-linear-gradient(45deg, rgba(217,154,43,0.10) 0 6px, transparent 6px 18px)`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (guarded so `.dark` wins; `localStorage` `cluttercore-theme`, applied as first action of `script.js`); `--color-bg: #241811`; `--color-surface: #2f2117`; `--color-surface-strong: #3b2a1d`; `--color-border: #f0e2c8`; `--color-text: #f4e8d0`; `--color-text-muted: #c9b295`; `--color-primary: #d95562`; `--color-accent: #e8ad4e`; `--color-teal: #6fb3ac`; `--color-forest: #8dbb9d`; dark shadows use `var(--color-border)` hard layer + `rgba(0,0,0,0.45) / 0.3 / 0.18` soft layers; dark `--clutter-pattern` uses reduced-alpha dots (`rgba(217,85,98,0.35)` / `rgba(111,179,172,0.3)`).
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 22px`; `--radius-pill: 999px`; stacked shadows: `--shadow-sm: 2px 2px 0 var(--color-border), 5px 5px 0 rgba(43,29,20,0.15)`; `--shadow-md: 3px 3px 0 var(--color-border), 8px 8px 0 rgba(43,29,20,0.15), 12px 12px 0 rgba(43,29,20,0.08)`; `--shadow-lg: 4px 4px 0 var(--color-border), 11px 11px 0 rgba(43,29,20,0.16), 18px 18px 0 rgba(43,29,20,0.08)`; `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`; `--spacing-gap: var(--space-6)`; `--sticker-tilt: rotate(-4deg)`; `--sticker-tilt-alt: rotate(3deg)`; `--z-nav: 900`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`.
- motion: `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; `--transition-fast: 120ms`; `--transition-normal: 240ms`; `prefers-reduced-motion: reduce` disables transforms, tilts, smooth anchor scrolling, and pattern animations.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Fraunces', 'DM Serif Display', Georgia, serif` (400-900); `--font-sans` / `--font-base: 'Nunito', 'Poppins', system-ui, sans-serif` (400/700/800).
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem`; fluid `clamp()`; pure hand-written CSS (no Tailwind utility classes); breakpoints ~640/768/1024px (rows collapse <640px).
- icons: Google Material Symbols Rounded; glyphs: `dark_mode`, `light_mode`, `menu`, `menu_book`, `local_cafe`, `potted_plant`, `pets`, `palette`, `music_note`, `star`, `person`, `check_circle`.

## COMPONENT OVERRIDES
- btn: `.btn` pill radius, 2px border, stacked shadow, `--font-display` bold label; hover `translate(-2px,-2px)` + `--shadow-md`; `:focus-visible` teal ring; active `translate(0,0)` + 1px hard shadow; `.btn--primary` (red, cream text), `.btn--secondary` (teal, cream text), `.btn--ghost` (transparent, border on hover), `.btn--danger`.
- card: `.card` with `--clutter-pattern`, 2px border, `--shadow-lg`, `--bg-secondary`; hover `translateY(-2px)` + shadow shift; `:focus-within` border `--color-teal`; alternating +/-1deg collage rotation straightening on hover/focus; decorative badges use `--sticker-tilt` / `--sticker-tilt-alt`.
- other: `.badge` tilted sticker labels; `.input` teal focus ring, valid forest border + check icon, ~800ms simulated submit; FAQ accordion `<h3><button>` + `grid-template-rows: 0fr`->`1fr` + rotating plus/close icon.

## SECTIONS
- header: sticky `.nav`, Fraunces wordmark, anchor links, theme toggle (`cluttercore-theme`), CTA, mobile `menu` collapse (`--z-dropdown`). Every section uses `--clutter-pattern` background (softened alpha behind long text) and tilted `.badge` label.
- hero: large Fraunces headline with 1 highlighted keyword (wavy accent underline or tilted highlight sticker), playful subhead, 2 CTAs (`.btn--primary` + `.btn--secondary`), 2-3 tilted sticker badges, `aria-hidden` decorative "shelf of trinkets" cluster (`menu_book`, `local_cafe`, `potted_plant`, `pets`, `palette`, `music_note` with stacked shadows).
- features: 3 cards (grid -> column), Material Symbol in tilted badge, Fraunces title, hover lift + tilt straighten.
- how_it_works: Fraunces numerals (`1`/`2`/`3`) in sticker badges, dashed connector (horizontal desktop, vertical mobile), icon + title + copy.
- testimonials: 3 collected-note quote cards with slight rotations, filled `star` icons (+ sr-only rating), quote, `person` avatar circle, name + quirky title.
- pricing: 3 tiers; middle tier featured with `--color-surface-strong` bg, tilted "Most Collected" badge, `--shadow-lg`, `.btn--primary` (others `.btn`), `check_circle` feature lists, Fraunces prices, reassurance line.
- faq: 5-6 playful Q&As in `grid-template-rows` accordion.
- cta: 1 large `.card` with dense pattern, big Fraunces headline, email form (~800ms loading -> success state).
- footer: secondary link cols (Product, Company, Support, Follow), Material Symbol social icons, copyright, softened pattern.

## DO / DONT
- do: soften `--clutter-pattern` alpha behind long text blocks; keep decorative trinkets `aria-hidden`, non-focusable, and non-overlapping with text/controls; apply `cluttercore-theme` first in `script.js`; use pure hand-written CSS with supplied tokens.
- dont: use `#ffffff` (`#fff8ec` only); mix Tailwind utility classes with custom CSS; let dense clutter obscure text readability or clickable controls.

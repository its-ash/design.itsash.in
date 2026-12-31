# THEME: Swiss Punk / New Wave
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Swiss Punk / New Wave (1978-1990), Basel/California rebellion against International Style; deconstructed 12-column Swiss grids, tilted layered type, wide tracking, stepped baselines, thick rules, photographic collage, Greiman-style digital gradients, hard offset shadows, hard edges; refs: April Greiman *Does It Make Sense?* (1986), Wolfgang Weingart *Typographische Monatsblatter*
- brand: fictional layout/design tool that "breaks the grid" (e.g., `"GRIDBREAK"`); coherent English copy; photos via `https://picsum.photos/seed/<seed>/<width>/<height>.jpg` with descriptive `alt`

## TOKENS
- light: `--color-bg: #f1f0ea` (`--bg-primary`); `--color-surface: #fefefe` (`--bg-secondary`, NEVER `#ffffff`); `--color-surface-strong: #e7e5db`; `--color-border: #16161a` (`--border-default`); `--color-text: #16161a` (`--text-primary`); `--color-text-muted: #4c4c50` (`--text-secondary`); `--color-primary: #ff2e63` (`--primary`); `--color-accent: #08b2e3` (`--secondary`); `--color-yellow: #ffd400`; `--color-success: #086d48` (`--text-success`, `--border-success`); `--color-error: #c41f2e` (`--text-error`, `--border-error`). Contrast rules: `--color-yellow` or `--color-accent` bg ALWAYS uses `#16161a` text in BOTH themes; `--color-primary` bg uses `#16161a` text for body copy (`#fefefe` only for large display `>= --text-2xl` bold)
- dark: `.dark` and `@media (prefers-color-scheme: dark) { :root:not(.light) { ... } }`; `--color-bg: #16161a`; `--color-surface: #1e1e24`; `--color-surface-strong: #282830`; `--color-border: #f1f0ea`; `--color-text: #f1f0ea`; `--color-text-muted: #a6a6ad`; `--color-success: #3ddc97`; `--color-error: #ff6b7a`; keep `--color-primary: #ff2e63`, `--color-accent: #08b2e3`, `--color-yellow: #ffd400` unchanged
- shape: `--radius-sm: 0px`, `--radius-md: 0px`, `--radius-lg: 0px`, `--radius-pill: 999px`; `--shadow-sm: 3px 3px 0 var(--color-border)`, `--shadow-md: 5px 5px 0 var(--color-border)`, `--shadow-lg: 9px 9px 0 var(--color-border)`; `--tilt-deg: -2.5deg`; `--rule-line: 3px solid var(--color-border)`; `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`, `--spacing-gap: var(--space-4)`; `--z-nav: 90`, `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--ease-standard: cubic-bezier(0.6, 0, 0.4, 1)`; `--transition-fast: 0.12s var(--ease-standard)`; `--transition-normal: 0.25s var(--ease-standard)`; `prefers-reduced-motion: reduce` disables all rotations, marquees, shimmer, and transforms (color changes only)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Archivo` (400-900) bound to `--font-base`/`--font-sans`/`--font-display` (`'Helvetica Neue', Arial, sans-serif` fallback) + `Space Mono` (`ui-monospace, monospace`) bound to `--font-mono`
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem`; fluid `clamp()` hero display; uppercase + wide tracking (`>= .08em`) on all display type/labels; stepped baselines (progressive line indents); oversized marginal numerals (`01 / 02 / 03`) in `--font-mono`
- icons: Google Material Symbols Rounded (`dark_mode`/`light_mode`, `check`, `add` rotating in FAQ, social icons); no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: canonical `.btn` (`700 var(--text-base)/1`, uppercase, `.08em` tracking, `--color-yellow` bg, `3px solid var(--color-border)`, `--shadow-sm`, `radius 0`); hover `rotate(var(--tilt-deg)) translate(-1px,-1px)` + `--shadow-md`; active `translate(2px,2px)` + `box-shadow: none`; focus-visible `3px solid var(--color-accent)` offset `3px`; `.btn--primary` (`--color-primary` bg, `#16161a` text); `.btn--outline` (transparent, 3px border); `.btn--danger` (`--color-error` bg, `#fefefe` light / `#16161a` dark); `.btn.is-loading` renders rotating `1em` square (`3px` border, one accent edge, no blur)
- card: canonical `.card` (`--color-surface`, `3px solid var(--color-border)`, `--shadow-lg`, `--space-6` padding, `rotate(0.8deg)`); alternate `.card--tilt-left` (`-1deg`) and `.card--tilt-right` (`0.8deg`); hover `translateY(-2px)` + hard shadow shift (no blur); focus-within border shifts to `--color-accent`; `.card--empty` uses tilted icon tile
- other: `.nav` (`--space-3 var(--space-6)`, `--color-surface`, `3px` border, `--shadow-md`, `rotate(-0.6deg)`); `.input` (`3px` border, `--shadow-sm`, focus border `--color-accent` + `0 0 0 3px color-mix(in srgb, var(--color-accent) 30%, transparent)`); `.badge` (`--radius-pill`, `#16161a` on `--color-accent`, `2px solid var(--color-border)`, `.06em` tracking, uppercase); stepped-baseline/collage flex stacks permitted `align-items: flex-start`; photographic collage uses `3px` borders, hard shadows, slight rotations, `grayscale(1) contrast(1.1)` + `mix-blend-mode: multiply/screen` primary/accent duotone; Greiman `linear-gradient` (`primary -> accent`) only on image overlays or thin strips

## SECTIONS
- header: sticky `.nav` with tilted brand wordmark, anchor links (Features, How It Works, Pricing, FAQ), theme toggle, `.btn--primary` CTA; mobile menu button (`aria-expanded`)
- hero: 2-3 stacked tilted display headline layers (negative margins, `z-index` layering, stepped baselines), subcopy, `.btn--primary` + `.btn--outline`, `.badge`, photographic collage cluster; optional repeating uppercase ticker strip below (e.g., `"DECONSTRUCT THE GRID / NEW WAVE / 1978-1990"`, duplicated track `aria-hidden="true"`)
- features: section label + `--rule-line`; 3 `.card`s with alternating tilt modifiers, Material icons in tilted icon tiles, headline, body
- how_it_works: 3 steps with oversized `--font-mono` numerals on stepped baselines, connecting `--rule-line` dividers, alternating left/right alignment
- testimonials: 3 quote cards (one `--color-accent` variant), picsum avatars with `3px` borders, `--font-mono` attributions, alternating tilts
- pricing: 3 tiers; middle tier featured (`--color-primary` `3px` border, `--shadow-lg`, extra tilt, `.badge` e.g. `"MOST WAVE"`); Material `check` feature lists, 1 `.btn` per tier; optional accessible monthly/annual toggle (`aria-pressed`)
- faq: `<details>`/`<summary>` or `button` accordion with rotating Material `add` icon
- cta: full-bleed `--color-primary` band with `#16161a` text, giant tilted type, newsletter `.input-group`
- footer: inverted block (`#16161a` bg / `#f1f0ea` text in light; `--color-surface-strong` in dark), Product/Company/Resources columns, Material social icons, small tilted wordmark, copyright

## DO / DONT
- do: extend canonical base classes in custom CSS (Tailwind permitted only if utilities map back to variables/base classes via `@layer`/`@apply`); keep rotations `<= 3deg` with `overflow-x: hidden` on `body`; keep `radius: 0px` everywhere except `.badge` (`999px`)
- dont: use `#ffffff` anywhere (use `#fefefe` surface / `#f1f0ea` bg); use blurred shadows; place Greiman gradients behind body text; use non-picsum photo URLs or raw inline SVGs

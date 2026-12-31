# THEME: Zen / Wabi-Sabi / Ma
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Japanese minimalism embracing imperfection, age, and asymmetry; generous negative space (*ma*); muted, earthen, contemplative tones; handmade tea-ceremony aesthetic with MUJI-like restraint; calm, zero saturated colors, zero loud gradients; optional subtle CSS-only grain via layered radial-gradients at <=3% opacity.
- brand: coherent fictional slow-living studio or mindfulness practice; spare, calm English copy with short sentences and zero exclamation marks; no lorem ipsum.

## TOKENS
- light: `--color-bg: #f2ede4` (`--bg-primary`); `--color-surface: #e9e1d2` (`--bg-secondary`); `--color-surface-strong: #ded2ba`; `--color-border: #c9bea9` (`--border-default`); `--color-text: #33302a` (`--text-primary`); `--color-text-muted: #71685c` (`--text-secondary`); `--color-primary: #7a4f36` (`--primary`); `--color-accent: #566349` (`--secondary`); `--color-ink: #4a4740`; `--color-on-primary: #f2ede4`; `--text-success: #4d6b3f`; `--text-error: #a4432e`; `--border-success: #566349`; `--border-error: #a4432e`; near-white fallback `#fefefe` (never `#ffffff`).
- dark: identical overrides under `@media (prefers-color-scheme: dark)` on `:root:not(.light)` and `:root.dark` (`localStorage` key `wabi-theme`); `--color-bg: #232019`; `--color-surface: #2b2720`; `--color-surface-strong: #363028`; `--color-border: #4a4437`; `--color-text: #ece4d3`; `--color-text-muted: #a99d89`; `--color-primary: #c19a6b`; `--color-accent: #9aab84`; `--color-ink: #d6cdba`; `--color-on-primary: #26221b`; `--text-success: #a9c08a`; `--text-error: #e0937b`; `--border-success: #9aab84`; `--border-error: #e0937b`; deepen shadows toward `rgba(0,0,0,.3+)`.
- shape: `--radius-sm: 3px`; `--radius-md: 10px`; `--radius-lg: 18px`; `--radius-pill: 999px`; `--organic-radius: 22px 6px 26px 4px / 14px 20px 8px 24px`; `--organic-radius-inverse: 6px 22px 4px 26px / 20px 14px 24px 8px`; `--hairline-crack: 1px solid var(--color-border)`; `--shadow-sm: 0 1px 3px rgba(51,48,42,.08)`; `--shadow-md: 0 3px 10px rgba(51,48,42,.10)`; `--shadow-lg: 0 6px 20px rgba(51,48,42,.12)`; `--space-1: 6px`; `--space-2: 12px`; `--space-3: 18px`; `--space-4: 28px`; `--space-6: 40px`; `--space-8: 56px`; `--space-12: 80px`; `--space-16: 112px`; `--space-24: 160px`; `--spacing-gap: var(--space-4)`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; section gaps `var(--space-16)` to `var(--space-24)`; prose max ~65ch.
- motion: `--ease-standard: cubic-bezier(.4,0,.2,1)`; `--transition-fast: 150ms`; `--transition-normal: 250ms`; calm surface swap `background-color var(--transition-normal), color var(--transition-normal)`; pure-CSS enso draw/fade entrance respecting `prefers-reduced-motion`; progressive enhancement via `.js` class on `<html>` if scroll-reveal is added.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + preconnect; `--font-sans: 'Shippori Mincho','Noto Serif JP','Iowan Old Style',Georgia,serif` (Shippori Mincho 400/500/600/700, Noto Serif JP 400/500); `--font-display: 'Shippori Mincho',serif`; body line-height >= 1.6.
- scale: `--text-xs: .75rem`; `--text-sm: .875rem`; `--text-base: 1rem`; `--text-lg: 1.125rem`; `--text-xl: 1.375rem`; `--text-2xl: 1.75rem`; `--text-3xl: 2.25rem`; `--text-4xl: 3rem`; `--text-5xl: 4rem`.
- icons: Google Material Symbols (Outlined) via Google Fonts (`<span class="material-symbols-outlined" aria-hidden="true">`); `dark_mode`, `light_mode`, `menu`, `close`, `person`, `check`, `expand_more`.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (`--color-primary` bg, `--color-on-primary` text), `.btn--ghost`, `.btn--danger`; `--organic-radius-inverse`, `--color-surface` bg, `--hairline-crack` border, `--shadow-sm`; hover `--shadow-md` + `translateY(-1px)`; focus-visible `outline: 1px solid var(--color-primary); outline-offset: 3px`; active `translateY(0)` + `scale(0.97)`.
- card: `.card` with `--color-surface` bg, `--organic-radius`, `--hairline-crack` border, `--shadow-md`, `--space-8` padding; hover `translateY(-2px)` + `--shadow-lg`; focus-within border `--color-primary`.
- other: hand-authored custom CSS only (no Tailwind/frameworks; optional `@layer tokens, base, components, layout, utilities`); strict BEM (`.block`, `.block__element`, `.block--modifier`); underline `.input` (`--color-primary` focus underline, `.input--valid` `--border-success` + check icon, `.input--invalid` `--border-error`); `<details name="faq">`/`<summary>` exclusive-open accordion with `grid-template-rows` transition; optional ceremony overlay modal (`--z-modal`).

## SECTIONS
- header: sticky `.nav` with `--organic-radius`, `--color-surface` bg, `--shadow-sm`, `--z-dropdown` mobile panel; brand left; links; 44x44 theme toggle (`wabi-theme` key) + primary CTA right; mobile `menu`/`close` trigger; skip link first.
- hero: asymmetric flex row (column on mobile), `var(--space-24)` vertical padding; offset text block beside pure-CSS enso ring (circle with brush-gap via `mask-image` gradient, `aria-hidden="true"`); `.badge` with Material Symbol above `--font-display` H1 (`--text-4xl`/`--text-5xl`, `--color-ink`); muted `--text-lg` subcopy <=55ch; `.btn--primary` + `.btn--ghost`.
- features: 3 `.card`s each with Material Symbol inside circular `--color-surface-strong` chip, H3, muted text; middle card staggered vertically (`translateY(24px)`) on >=768px only.
- how_it_works: semantic `<ol>` of 3 steps; decorative Japanese numeral (`一` / `二` / `三`, `aria-hidden="true"`) or Material Symbol, title, short text; hairline path connector border (horizontal desktop, vertical mobile).
- testimonials: 3 `<blockquote>`/`<cite>` items with muted text, generous line-height, Material `person` chip (no photos); middle quote offset for asymmetry.
- pricing: 3 `.card` tiers; middle tier emphasized (`--color-surface-strong` bg, `.badge` "Most chosen", `--shadow-lg`, larger padding, `.btn--primary`; sides `.btn`); Material `check` feature lists; optional billing toggle as `radiogroup` with `aria-live` price updates.
- faq: `<details name="faq">`/`<summary>` flex row (`align-items: center`), `expand_more` rotating 180deg, CSS `grid-template-rows` animation, state shown via icon + border.
- cta: full-bleed `--color-surface-strong` band in `--organic-radius` container; centered column, H2, one spare sentence, large `.btn--primary`, underline `.input-group` newsletter capture with `aria-live="polite"`.
- footer: multi-column flex (column on mobile); brand + one-line description, secondary link groups (Product, Company, Support), Material Symbol social links (`aria-label`), legal line, "Back to top" anchor; muted links with hover underline; no dead `href="#"` links.

## DO / DONT
- do: apply `--organic-radius` / `--organic-radius-inverse` across nav, cards, inputs, buttons, and CTA band; preserve generous *ma* negative space and ~65ch prose cap; write pure custom CSS with BEM.
- dont: use image files, SVG assets, inline SVGs, local icon files, emoji icons, Tailwind/frameworks, saturated colors, loud gradients, `#ffffff` pure white, exclamation marks in copy, or `href="#"` dead links.

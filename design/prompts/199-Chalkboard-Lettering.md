# THEME: Chalkboard Lettering
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: cafe chalkboard signage, hand-lettered display type, matte slate ground, radial-gradient `--chalk-texture` dust grain, doodled `2px dashed` borders, alternating element tilts (`--wobble`, `-0.4deg`/`0.6deg`)
- brand: cafe/hospitality or creative product with real English cafe-chalkboard copy; no lorem ipsum

## TOKENS
- dark: native default in `:root`; `--bg-primary` `#1f2421`; `--bg-secondary`/`--color-surface-2` `#262b27`; `--primary`/`--text-primary` `#f5f5f0`; `--secondary`/`--text-secondary` `#b8bdb4`; `--border-default` `#323830`; `--text-success`/`--border-success`/`--color-chalk-teal` `#8fd9c4`; `--text-error`/`--border-error`/`--color-accent` `#f4a6c1`; `--color-chalk-yellow` `#f5e08a`
- light: `.light` class + `@media (prefers-color-scheme: light)`; warm near-white chalk-paper grounds `#fefefe` / `#f2f1ea` paired with `#1f2421` slate text; validate AA contrast in both modes
- shape: `--radius-sm` `3px`; `--radius-md` `8px`; `--radius-lg` `16px`; `--shadow-sm` `0 2px 6px rgba(0,0,0,0.40)`; `--shadow-md` `0 0 8px rgba(245,245,240,0.18)`; `--shadow-chalk-dust`; `--shadow-chalk-glow`; `--spacing-gap` `16px`; `--z-dropdown` `100`, `--z-modal` `200`, `--z-toast` `300`; CSS-only `border-bottom` or `::after` chalk-stroke heading underlines
- motion: `--transition-fast` `0.15s`; `--transition-normal` `0.3s`; `--ease-standard` `cubic-bezier(0.34, 1.2, 0.64, 1)`; slight counter-rotation lift on button hover

## TYPOGRAPHY & ICONS
- fonts: Caveat (display/headings, `--font-display`, fallback `'Kalam', cursive`); Patrick Hand (body, `--font-base`, fallback `'Comic Neue', cursive`)
- scale: generous `--font-display` headings (`--text-4xl`/`--text-5xl` hero) with slight `--wobble` rotation and chalk-white color
- icons: Google Material Symbols Outlined (`dark_mode`/`light_mode`, `check`, `expand_more`, `error`, social icons)

## COMPONENT OVERRIDES
- btn: `.btn` transparent chalk-outline; `.btn--primary` chalk-filled (`#f5f5f0` bg, dark text) + `--shadow-chalk-dust`; hover `--shadow-chalk-glow` + slight counter-rotation lift; focus-visible `outline: 2px solid var(--color-chalk-yellow); outline-offset: 3px`; active `scale(0.97)` + wobble; disabled `opacity: 0.4`; `.btn--danger` pink `--color-accent` border/text in both modes
- card: `.card` slate surface, dashed/solid uneven borders, `--radius-lg`, `--shadow-chalk-dust`, `--chalk-texture` grain; `:focus-within` chalk-yellow border; `.is-loading` shimmer
- other: plain CSS driven by tokens (no Tailwind unless mapped to tokens); strict BEM (`.btn--primary`, `.card__title`, `.faq__item`); `.badge` pill outline in `--color-chalk-teal`, rotated `1deg`, display font; `.input` focus uses chalk-yellow underline; native `<details>`/`<summary>` FAQ (no JS required)

## SECTIONS
- header: display-font wordmark, nav links, theme toggle (`aria-label="Toggle dark mode"`), primary CTA
- hero: `.badge` above title, `--text-5xl` display headline with doodled CSS underline flourish, subheadline, `.btn--primary` + `.btn` CTAs
- features: 3 `.card`s in responsive flex row with Material icon, title, description
- how_it_works: 3 steps with large rotated `--font-display` numerals in `--color-chalk-yellow`, connected by CSS `::after` dashed border lines
- testimonials: 2-3 quote cards with display-font chalk quotation marks and attribution
- pricing: 3 tiers; middle tier highlighted with `--color-chalk-yellow` dashed border, `--shadow-chalk-glow`, `"Most Popular"` `.badge`; `check` icon feature lists + CTA
- faq: `<details>`/`<summary>` accordion with chalk borders and `expand_more` icon
- cta: full-width chalkboard panel with dashed doodle border, headline, primary button (newsletter/email validation in final CTA or footer with `aria-live="polite"`)
- footer: 3 secondary link columns (Product, Company, Support), copyright line, Material Symbols social icons

## DO / DONT
- do: default to `#1f2421` matte slate with `--chalk-texture` on body and cards; apply alternating subtle element rotations (`-0.4deg` / `0.6deg`)
- dont: add extra HTML tags for chalk underlines (use `border-bottom` / `::after`); use Tailwind unmapped to tokens; use inline SVGs or local icons

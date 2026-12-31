# THEME: Formicapunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1980s corporate futurism & retrofuturism; Formica surfaces, neon Miami-Vice pastels + chrome, geometric 80s corporate styling, 40px perspective grid patterns, glass towers, optimistic 80s consumer future; dark-mode default.
- brand: Confident, optimistic, corporate-futurist English copy across all sections.

## TOKENS
- dark: default theme; `--color-bg:#170f2e`; `--color-surface:#241a44`; `--color-surface-strong:#2e2158`; `--color-border:#5b4b96`; `--color-text:#f4eefe`; `--color-text-muted:#b6a7dd`; `--color-primary:#ff5fa2`; `--color-accent:#2fe6d8`; `--color-chrome:#c9c3e0`; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; `--bg-image:linear-gradient(180deg, #170f2e 0%, #291a4e 55%, #170f2e 100%)`; `--grid-lines` (fine 40px repeating teal/pink grid lines behind page & raised surfaces); `--neon-edge:linear-gradient(90deg, var(--color-primary), var(--color-accent))`.
- light: `@media (prefers-color-scheme: light)` + `.light` class (mirroring `.dark`); Formica warm pastel bg (`#f4eefe` or `#fef6fa`, never `#ffffff`, near-white `#fefefe`), dark `#170f2e`-family text, contrast-adjusted neon pink/teal accents, re-tuned visible glows & shadows.
- shape: `--radius-sm:2px`, `--radius-md:4px`, `--radius-lg:8px`, `--radius-pill:999px`; `--shadow-sm`, `--shadow-md`, `--shadow-lg` (pink/cyan neon glow + dark drop shadow); `--space-1`..`--space-24`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard:cubic-bezier(0.2, 0, 0, 1)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts substituting Eurostile/Bank Gothic: `Michroma` or `Orbitron` (`--font-display`), `Rajdhani` or `Chakra Petch` (`--font-sans`), `Space Mono` (`--font-mono`).
- scale: uppercase display headings w/ tight letter-spacing; chrome text accents (`--color-chrome`).
- icons: Google Material Symbols (`dark_mode`, `light_mode`, chevrons, etc.).

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--neon-edge` gradient w/ dark text; `.btn--secondary` uses `--color-surface-strong` w/ border; hover `box-shadow:var(--shadow-md)` + `translateY(-1px)`; focus `outline:2px solid var(--color-accent); outline-offset:2px`; active `scale(0.97)` / `translateY(0)`; `.btn-danger` distinct in both modes.
- card: `--color-surface` bg, `--neon-edge` top border via `border-image`, `--shadow-md`, `--radius-lg`; hover glow shift + `translateY(-2px)`.
- other: Tailwind CSS (`@layer`/`@apply`) or clean custom CSS mapped to `.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.input-group`, `.badge`; `--neon-edge` applied as top border/underline on nav, cards, buttons; `--grid-lines` behind page & raised surfaces; geometric section dividers.

## SECTIONS
- header: `.nav` w/ `--neon-edge` underline/top border, `dark_mode`/`light_mode` toggle.
- hero: uppercase 80s corporate-futurist display headline, perspective `--grid-lines` backdrop, `--color-chrome` accents, neon CTAs.
- features: 3 `.card`s w/ `--neon-edge` top borders & neon glow hover.
- how_it_works: 3 steps collapsing from row to single column on mobile.
- testimonials: quote cards w/ names & roles.
- pricing: 3 tiers; recommended middle tier elevated w/ stronger neon glow & `.badge` ("MOST POPULAR").
- faq: `<details>`/`<summary>` or ARIA accordion w/ rotating Material Symbol chevron.
- cta: newsletter/signup `.input-group` w/ `--color-accent` focus ring & `aria-live="polite"`.
- footer: secondary links (About, Privacy, Terms, Contact) + social Material Symbol icon buttons w/ `aria-label`s.

## DO / DONT
- do: keep dark mode as default; retune all neon glows & shadows for `.light` mode; use `--grid-lines` and `--neon-edge` consistently as signature motifs.
- dont: no pure `#ffffff` (use `#fefefe` if near-white needed), no raw inline SVG or local icon files, no lorem ipsum, no mixed class-naming conventions.

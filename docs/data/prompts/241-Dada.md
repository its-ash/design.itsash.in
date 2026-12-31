# THEME: Dada
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dadaism (1916-1924): Zurich Cabaret Voltaire, Berlin photomontage (Hannah Höch), political montage (Heartfield); anti-art, absurd, provocative, chance composition, collage of found media; sharp `0px` edges, hard offset shadows, torn-paper rotation (`--tear-rotate-a`/`--tear-rotate-b`), ransom-note mixed-font headlines, newsprint texture
- brand: fictional anti-design creative toolkit; English Dada manifesto voice (absurd/provocative copy with genuinely clear, actionable labels, CTAs, and error messages); no lorem ipsum

## TOKENS
- light: default; reproduce Dada `:root` verbatim + semantic layer: `--color-bg: #eae4d6; --color-surface: #f5f1e6; --color-surface-strong: #ded4b8; --color-border: #16151a; --color-text: #16151a; --color-text-muted: #4a473f; --color-primary: #c21807; --color-accent: #e8b700; --color-newsprint: rgba(22,21,26,0.06); --text-success: #2e6b3f; --text-error: #a51605; --border-error: #a51605; --border-success: #2e6b3f`; semantic map `--primary: var(--color-primary); --secondary: var(--color-accent); --bg-primary: var(--color-bg); --bg-secondary: var(--color-surface); --text-primary: var(--color-text); --text-secondary: var(--color-text-muted); --border-default: var(--color-border)`. Max near-white `#fefefe`; `--color-accent` yellow is fill/bg only with dark text on light bg
- dark: `:root.dark` + `@media (prefers-color-scheme: dark) { :root:not(.light) }`: `--color-bg: #16151a; --color-surface: #1f1d24; --color-surface-strong: #2a2731; --color-border: #eae4d6` (ink inverts to cream, auto-inverting shadows); `--color-text: #eae4d6; --color-text-muted: #a49e90; --color-primary: #e8452e; --color-accent: #e8b700` (pair with `#16151a` text); `--color-newsprint: rgba(234,228,214,0.07); --text-success: #8fce9a; --text-error: #ff8a7a; --border-error: #ff8a7a; --border-success: #8fce9a`; override `.dark .btn--primary { color: #16151a; }` (yellow text on dark permitted; audit all red/yellow pairings)
- shape: all radii `0px`; hard offset ink shadows only (`2px 2px 0`, `4px 3px 0`, `6px 5px 0` via `var(--color-border)`), zero blur/glow; `--tear-rotate-a`, `--tear-rotate-b` (nav <=1.5deg); `--spacing-gap: var(--space-6); --z-dropdown: 1000; --z-modal: 1100; --z-toast: 1200`; clean custom CSS only (no frameworks); BEM + fixed ransom-note utilities `.u-rn-stencil`, `.u-rn-display`, `.u-rn-mono`, `.u-tilt-a`, `.u-tilt-b`, `.u-tilt-c`
- motion: `--transition-fast: 120ms var(--ease-standard); --transition-normal: 240ms var(--ease-standard)`; extend `prefers-reduced-motion` to disable all animations, transitions, and hover transforms (static tilts may remain)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect` replacing system stacks: `--font-sans` / `--font-mono: 'Courier Prime'`; `--font-display: 'Playfair Display'` (regular, italic, 700); `--font-stencil: 'Archivo Black'`
- scale: ransom-note headlines mix `--font-stencil`, `--font-display`, `--font-sans` per word (`.u-rn-*` + `.u-tilt-*`); single `<h1>`; fluid sizing; guard rotated elements at 320px (`overflow-x: hidden` on body only if necessary)
- icons: Google Material Symbols Outlined only (may rotate/offset via utilities); `dark_mode`/`light_mode`, `menu`, `check`, `close`, `expand_more`, oversized decorative icons in photomontage

## COMPONENT OVERRIDES
- btn: hover `--tear-rotate-b` + `translateY(-1px)`; focus 3px `--color-primary` ring, 2px offset (switch to accent in dark if needed); active snap-flat (`transform: none`); `.btn--loading`, `.btn--success`, `.btn--error`, `.btn-danger` distinct in both themes
- card: ink border, hard shadow, newsprint texture; hover `translateY(-2px)` + shadow shift; `:focus-within` shifts border to `--color-primary` or accent; `.card--skeleton`, `.card--empty`
- other: `.input` focus primary border + hard-shadow ring, valid success + `check`, invalid error + `error` icon + red text; modal not required (if added, opening/open/closing CSS transitions + `--z-modal`)

## SECTIONS
- header: sticky `.nav` (rotation <=1.5deg), ransom-note mixed-font wordmark, inline links, theme toggle, small `.btn` CTA; mobile `menu` panel (`--z-dropdown`, `Esc` + outside click close)
- hero: rotated `.badge` ("CABARET VOLTAIRE - EST. 1916"), ransom-note `<h1>` (one word `--color-primary`, one accent), `--font-display` italic subline, `.btn--primary` + `.btn`; CSS photomontage strip (`aria-hidden="true"`): 3-5 overlapping rotated surface panels, 2px ink borders, hard shadows, oversized Material Symbols, optional grayscale/contrast `picsum` images
- features: ransom-note `<h2>` + serif kicker; 3 `.card` blocks alternating `--tear-rotate-a`/`--tear-rotate-b`, rotated icon tile (`--color-primary` or `--color-accent` with paired ink), mixed-font `<h3>`, `--font-sans` copy, optional link
- how_it_works: `<ol>` 3 steps; desktop chance-composition stagger (middle step vertically offset), huge `--font-stencil` `01`/`02`/`03` in `--color-primary`, CSS dashed/torn connectors; mobile single column without stagger/connectors
- testimonials: 3 `<figure><blockquote>` newspaper clippings (`--color-surface`, newsprint texture, ink border, distinct tilts), oversized serif quote mark (`aria-hidden`), `--font-display` italic quote, `<figcaption>` stencil caps + muted role, fictional Dada personas
- pricing: 3 cards; middle featured (thicker ink border, rotated `.badge` "MOST PROVOCATIVE", slight scale/offset, `.btn--primary`; others `.btn`); stencil names, large `--font-display` prices, `check`/`close` lists (`--text-success`/`--text-error` + visible text)
- faq: 5-6 item accordion (`.faq__trigger`, `role="region"`, rotating `expand_more` 180deg, independent toggles)
- cta: full-bleed `--color-primary` band (dark uses 2.3 contrast override), giant ransom-note statement, email `.input-group` + `.btn--primary` (demo loading -> success/invalid `aria-live="polite"`, clear non-absurd error copy)
- footer: `--color-surface-strong` band (dark: deepest surface), secondary link columns (Manifesto, Archive, Contact, Legal), repeated wordmark, small print, decorative rotated "ANTI-ART" stamp (`aria-hidden="true"`)

## DO / DONT
- do: reproduce Dada `:root` block verbatim; organize `style.css` with section comments (tokens, base, utilities, components, sections, dark mode, reduced motion); keep `.dark .btn--primary` ink `#16151a`
- dont: introduce Tailwind or any CSS framework; use rounded corners (`>0px`), blurred/glow shadows, pure `#ffffff`, yellow text on light bg, inline SVGs, emoji-as-icons, or ad-hoc utility classes outside `.u-rn-*`/`.u-tilt-*`

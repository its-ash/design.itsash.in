# THEME: Brat
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-present; Charli XCX *Brat* album campaign look; single toxic lime-green field (`#8ACE00`), low-res stretched Arial display text, deliberately blunt, lo-fi, confrontational, cool, ironic; flat to the point of rudeness (0px radius, no shadows, hard 1px borders, linear easing)
- brand: fictional simple utility app (e.g., "brat."); English all-lowercase, deadpan, blunt, ironic, confident copy, short lines, zero exclamation-mark hype; tone examples: subline "it does exactly what it says. nothing else.", testimonial "it works. that's the review.", tiers "free" / "the one you want" / "too much", toast "you're in."

## TOKENS
- light: (default lime field) `--bg-primary: #8ace00`; `--bg-secondary: #97d611`; `--bg-tertiary: #a4e022`; `--text-primary: #0e0e0e`; `--text-secondary: #2c2c2c`; `--primary: #0e0e0e` (button fill); `--accent: #fefefe` (never `#ffffff`); `--border-default: #111111`; `--text-success: #0d5c00`; `--border-success: #0d5c00`; `--text-error: #b00000`; `--border-error: #b00000`
- dark: (mandatory) `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--bg-primary: #0e0e0e`; `--bg-secondary: #191b0e` (dark olive); `--bg-tertiary: #23260f`; `--text-primary: #8ace00`; `--text-secondary: #b9e56b`; `--primary: #8ace00` (lime fill, black text); `--accent: #fefefe`; `--border-default: #8ace00`; `--text-success: #a4e022`; `--text-error: #ff5252` + matching border tokens; `localStorage` key `brat-theme`
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--shadow-sm: none`; `--shadow-md: none`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`; `--text-stretch: scaleX(1.12)`; `--text-blur: blur(0.4px)`; 1px `--border-default` borders and surface shifts only
- motion: `--transition-fast: .1s`; `--transition-normal: .18s`; `--ease-standard: linear`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Archivo', sans-serif` (Google Fonts 400/500/700 for body); `--font-display: Arial, 'Helvetica Neue', sans-serif` (explicit exception: local Arial stack for stretched brand & hero headline only)
- scale: hero `h1` fluid `clamp(3rem, 14vw, 10rem)` lowercase with `transform: var(--text-stretch)` and `filter: var(--text-blur)`; stretch/blur applied ONLY to nav brand and hero headline
- icons: Google Material Symbols Outlined via Google Fonts (`dark_mode`, `light_mode`, `check`, `error`, `add`, `close`, `person`)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary` (1px outline, transparent fill), `.btn--danger` (red fill/border, white text in light; `#ff5252`-driven in dark), `.btn--success`, `.btn--error`, `.is-loading`; lowercase label, 1px `--border-default`, 0px radius; light mode black fill + lime text, dark mode lime fill + black text; hover `opacity: 0.8`; `:focus-visible` 2px solid outline + 2px offset; disabled `opacity: 0.35`, greyscale; success/error revert after ~2s
- card: `.card`, `.card--skeleton`, `.card--empty`; `--bg-secondary`, 1px `--border-default`, 0px radius, `padding: var(--space-6)`; hover shifts to `var(--bg-tertiary)` (optional `translateY(-2px)`); `:focus-within` border `var(--primary)` + 2px ring
- other: `.badge`, `.input-group` (`--bg-secondary`, 1px border, 0px radius); native `<details>`/`<summary>` FAQ accordion with 1px dividers and Material `add` rotating 45deg (no stretched text); fixed bottom-center toast (`--z-toast`, inverted `--primary` fill / `--bg-primary` text, Material `close`, auto-dismiss 4s, fade-only under reduced motion); Tailwind `@layer components` or matching custom CSS

## SECTIONS
- header: flex nav, 1px bottom border, stretched lowercase brand, 3-4 anchor links (wrap on mobile), theme toggle (`brat-theme`), CTA button
- hero: full-bleed lime field, giant stretched+blurred lowercase `h1`, deadpan subline, primary CTA + secondary text link; optional CSS marquee divider strip (repeating lowercase phrase, duplicated content `aria-hidden="true"`, paused under reduced motion)
- features: 3 `.card`s (1 col mobile -> 3 cols >=768px), Material icon, lowercase blunt title, 1-2 line deadpan description
- how_it_works: 3 steps (flex col -> row), oversized numerals (`01` / `02` / `03`), Material icon per step, 1px dividers, short blunt copy
- testimonials: 3 `.card` quotes in ironic Brat voice, "name - role" attribution, initials block or Material `person` avatar (no external images)
- pricing: 3 `.card` tiers ("free", "the one you want", "too much"); middle tier inverted (`background: var(--primary); color: var(--bg-primary)`), Material `check` lists, full-state `.btn`
- faq: 5-6 blunt Q&As via `<details>`/`<summary>` with rotating `add` icon
- cta: stretched closing line + email capture `.input-group`; JS validation sets `aria-invalid`, live-region error, loading -> success button, fires toast ("you're in.")
- footer: 1px top border, flex wrap, brand mark, secondary links (about, privacy, terms, contact, text social links), small print

## DO / DONT
- do: keep linear easing, 0px radius, `none` shadows, `#0e0e0e` body text on lime; test down to 320px; pause marquee/spinner/rotations under `prefers-reduced-motion`
- dont: never place `--accent` (`#fefefe`) text on lime `#8ace00` (fails contrast); never use `#ffffff` (use `#fefefe`); never stretch/blur body text, FAQ, or controls; no gradients, glassmorphism, soft shadows, or exclamation-mark hype

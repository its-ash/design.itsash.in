# THEME: Neumorphism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Soft UI Neumorphism; pastel surfaces with 145deg gradients, embossed/debossed dual shadows, 12-16px rounded corners, zero hard 1px borders; monochromatic discipline where pastel accents appear only in gradients, icon tints, and highlights.
- brand: real persuasive English copy (no lorem ipsum); no external images required (hero visual uses CSS shapes + Material icons; testimonial avatars use Material `person` inside debossed circles); Tailwind CSS (CDN/build) + `@layer`/`@apply` classes (`.btn`, `.card`, `.neu-input`, `.pricing-card`); consistent BEM (`.pricing-card__title`, `.pricing-card--featured`).

## TOKENS
- light: pastel palette Soft Blue `#C8E0F4`, Soft Pink `#F5E0E8`, Soft Grey `#E8E8E8` (+-30% tints/shades); page bg `#E8E8E8`-`#e4ebf2` range (never `#ffffff`; `#fefefe` only if near-white needed); darkened text (e.g. `#3a4a5a`) for AA on pastels; `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; `--shadow-light: rgba(255,255,255,0.8)`, `--shadow-dark: rgba(0,0,0,0.1)`, `--emboss: -5px -5px 15px var(--shadow-light), 5px 5px 15px var(--shadow-dark)`, `--deboss: inset -5px -5px 15px var(--shadow-light), inset 5px 5px 15px var(--shadow-dark)`, `--surface-gradient: linear-gradient(145deg, var(--grad-a), var(--grad-b))`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; monochromatic soft deep desaturated slate/grey (`#2a2d33` range) with inverted `--shadow-light` (subtle lighter glow) and `--shadow-dark` (deeper black); no hard lines or high-contrast edges.
- shape: `--radius-sm: 12px; --radius-md: 14px; --radius-lg: 16px; --shadow-sm; --shadow-md; --spacing-gap; --z-dropdown; --z-modal; --z-toast`; no solid 1px borders (`--border-default` only as subtle focus aid).
- motion: `--transition-fast: 150ms` (press feedback); `--transition-normal`; `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Poppins` (`--font-heading`, headings) + `Inter` (`--font-base`, body).
- scale: darkened slate text (`#3a4a5a`) on light pastel surfaces for AA contrast.
- icons: Google Material Symbols only (`light_mode`, `dark_mode`, `person`, `check`, `close`, `error`, chevron); no inline SVGs or local files.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-ghost`, `.btn-danger` (distinct in both themes); `var(--surface-gradient)` + `--emboss`; `:active` transitions to `--deboss` + `scale(0.97)` over `150ms`; focus ring via `outline`/`box-shadow` visible against soft shadows in both themes.
- card: `.card`, `.pricing-card`, `.card--skeleton` (shimmer), empty state; `var(--surface-gradient)` + `--emboss` + `--radius-md/lg`; hover `translateY(-2px)` + shadow shift; `:focus-within` subtle border highlight.
- other: `.neu-input` (`--deboss` well, soft outer focus ring, valid tint + `check`, invalid tint + `error` icon + error container); debossed toggle tracks & progress bars; "Get Started" modal triggered by CTAs (opening/open/loading/success-error/closing animations, backdrop, Material close, focus trap, `Esc`/overlay close).

## SECTIONS
- header: logo, nav links, theme toggle, embossed primary CTA.
- hero: headline, subheadline, embossed primary CTA + debossed ghost CTA, CSS-built soft neumorphic visual (embossed card cluster or mock app panel with CSS shapes & Material icons).
- features: 3 embossed cards, debossed circular icon well, title, description; hover `translateY(-2px)` + `:focus-within` highlight.
- how_it_works: 3 numbered steps with debossed step indicators connected by soft lines (vertical stack on mobile).
- testimonials: >=2 cards with debossed avatar circles (Material `person`), quote, name, role.
- pricing: 3 tiers; middle visually elevated (stronger `--emboss` + accent tint); `check`/`close` Material icons; distinct `.btn-danger`/secondary styles in both themes.
- faq: `<details>`/`<summary>` or ARIA accordion with smooth CSS open/close transition and rotating chevron.
- cta: full-width soft panel with headline, subheadline, large embossed button wired to JS loading/success simulation (and modal trigger).
- footer: grouped secondary link columns, social Material icons in debossed circles, copyright.

## DO / DONT
- do: apply `var(--surface-gradient)` (145deg) and `--emboss`/`--deboss` globally; redefine `--shadow-light`/`--shadow-dark` in dark mode; darken pastel text tokens for AA contrast; include focus-trapped "Get Started" modal.
- dont: use solid 1px borders as primary styling; use flat saturated accent blocks or `#ffffff` page bg; leave mid-grey low-contrast text on pastel surfaces.

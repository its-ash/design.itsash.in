# THEME: Comic Book / Pop Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1960s comic book & pop art; bold, colorful, narrative sequential panels, speech & thought bubbles, Ben-Day dots, halftone screens, thick ink outlines, jagged explosion bursts, newsprint grain, heroic action energy; stepped/snappy motion and blur-free hard offset shadows override generic smooth transitions
- brand: real themed English marketing copy across every section; creative license; no lorem ipsum

## TOKENS
- light: `--primary: #FFDD00` (Bright Yellow); `--primary-red: #FF3333`; `--primary-blue: #0066CC`; `--ink: #000000`; `--paper: #fefefe` (never `#ffffff`); `--bg-primary`, `--bg-secondary`, `--text-primary` (`#000` on light/yellow), `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; `--halftone-dot-size`, `--ben-day-color`; subtle CSS newsprint paper grain on light backgrounds
- dark: "Night Issue" comic (`.dark` on `<html>` + `@media (prefers-color-scheme: dark)`); deep newsprint black/blue grounds (`#111` / `#0a0f1a`), `#FFDD00` and `#FF3333` kept bright for contrast, light `#fefefe`/`#FFDD00` text, ink borders become `#FFDD00` or white for visibility
- shape: `--ink-border: 3px solid #000`; `--ink-border-thick: 4px solid #000`; `--comic-shadow: 4px 4px 0 #000` (0 blur, hard offset); `--radius-sm` small on buttons, `0` on sharp panels; `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md` (blur-free hard offset); `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.25s`; `--ease-standard: steps(3, end)` (overrides smooth easing); panel corner scale-in reveals and speech-bubble pop-in scale bounce on scroll (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Bangers` (`--font-display`) + `Comic Neue` or `Inter` (`--font-base`)
- scale: ALL-CAPS `Bangers` display headlines with slight letter-spacing; readable body copy
- icons: Google Material Symbols only (`bolt`, `flash_on`, `star`, `thumb_up`, `help`, `close`, `menu`, `light_mode`, `dark_mode`, check)

## COMPONENT OVERRIDES
- btn: `--ink-border`, `--radius-sm`, `--comic-shadow`; `.btn-primary`/`.btn--primary` (yellow bg), `.btn-secondary` (blue bg), `.btn-danger` (distinct in both themes); hover hard color shift + `2px 2px 0` shadow offset; active `scale(0.97)`
- card: `.card`/`.panel` on `--bg-secondary`, `--ink-border`, 0px radius, `--comic-shadow`; hover `translateY(-2px)` + `6px 6px 0 #000` shadow; skeleton uses halftone shimmer; numbered corner tabs ("PANEL 01"-"PANEL 07"), panel gutters, occasional `rotate(-1deg)` tilt
- other: `.speech-bubble` (rounded rect + `::after` ink-bordered triangle tail); thought bubble (3 descending dots); jagged `.burst` badges via `clip-path: polygon(...)` (12-16 points) in yellow/red + ink border; Ben-Day dots (`radial-gradient(var(--ben-day-color) 20%, transparent 21%); background-size: 12px 12px`) + halftone overlays; BEM throughout (`.panel__title`, `.panel--featured`, `.btn--primary`)

## SECTIONS
- header: sticky ink-bordered bar; `Bangers` logo, nav links (hover hard color shift + underline), theme toggle, mobile `menu` button opening flex dropdown (`--z-dropdown`)
- hero: "PANEL 01" full-width Ben-Day dot ground, giant `Bangers` headline + jagged "POW!" burst badge, speech-bubble subheadline, yellow `.btn-primary` + blue `.btn-secondary`
- features: "PANEL 02" 3 comic-panel cards, each with Material icon inside a burst shape, `Bangers` title, copy
- how_it_works: "PANEL 03" 3 sequential numbered panels (1 -> 2 -> 3) visually connected; tilted/straight panels with icon, title, speech-bubble description
- testimonials: "PANEL 04" 3 speech-bubble testimonials with varied tails, ink-bordered circular avatars, `star` icon ratings, `Bangers` names, plus a jagged burst-bubble "Villain" quote variant for contrast
- pricing: "PANEL 05" 3 tiers; middle tier yellow background + jagged "MOST WANTED!" burst badge; `Bangers` price, check-icon feature list, `.btn-primary` / `.btn-danger` (downgrade/destructive)
- faq: "PANEL 06" `<details>`/`<summary>` or ARIA accordion; bold ink question, thought-bubble answer container
- cta: "PANEL 07" full-bleed red or yellow burst ground, giant `Bangers` headline, single primary CTA
- footer: ink-bordered `--bg-secondary`, brand mark, 2 flex link columns, Material icon social links, copyright; bold hover color shift

## DO / DONT
- do: use `steps(3, end)` timing, 0-blur hard offset shadows (`4px 4px 0 #000`), `#fefefe` paper, numbered sequential panel tabs, Ben-Day dot patterns, and `clip-path` bursts
- dont: use blurred shadows, smooth fades, `#ffffff`, raw SVGs, or mixed naming conventions

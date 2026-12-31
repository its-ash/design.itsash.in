# THEME: Aaru Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-mode scientific observatory aesthetic; pure black canvas, one vivid electric-blue section, single acid-lime primary action accent, ultra-light w330 typography, flat 1px-bordered shadowless surfaces, numbered annotations
- brand: invent fictional brand, product, and English copy; forbid "Aaru", its logo, trademarks, or product names

## TOKENS
- light: define light-mode tokens (`#fefefe` near-white bg, never pure white; contrast-paired dark text) + required `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: dominant mode under `.dark` & `@media (prefers-color-scheme: dark)` (`localStorage` + toggle); `--color-void-black:#000000` (canvas); `--color-carbon:#0a0a0a`; `--color-graphite:#18181b` (card surface); `--color-frost:#ffffff`; `--color-ash:#bababa`; `--color-smoke:#9d9d9d`; `--color-slate:#858484`; `--color-reactor-lime:#ebfb10` (primary action fill / announcement bar); `--color-plasma-blue:#1019ec` (full-bleed chromatic section)
- shape: `--spacing-8:8px` base rhythm (`12/16/20/24/28/32/40/48/64/80/96/128px`); `--spacing-gap`; `--radius-sm/md/lg`: `0px` on buttons/inputs/tags, `6px` max on cards only; `--shadow-sm/md:none`; `1px` inverted borders (white on dark, black on blue)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` (Google Font substitute: Inter, Söhne-like, or General Sans) & `--font-display`; OpenType `"ss01" on, "tnum" on, "ss02" on`; weight `330` default (`400` only for body `>2` lines; never `500+`)
- scale: `--text-caption:12px` (uppercase `+0.080em` announcement); `--text-body:15px` (w400 `#9d9d9d`, `+0.025em` / `0.375px`); `--text-subheading:20px` (`-0.025` to `-0.050em`); `--text-heading-sm:30px`; `--text-heading:34px`; `--text-heading-lg:40px`; `--text-display:50px` (w330, `-0.025em` / `-1.25px`, lh 1.20); positive tracking (`0.025-0.080em`) on `<=16px`, negative (`-0.025` to `-0.050em`) on `>=20px`
- icons: Google Material Symbols/Icons; nav brand uses 4-dot cluster icon; footer has no icons

## COMPONENT OVERRIDES
- btn: `0px` radius, w330 uppercase `+0.040em` tracking; Ghost (transparent, `1px` white border, white text); Filled nav (white bg, black text); Filled CTA (`#ebfb10` lime bg, black text)
- card: `6px` radius only, `30px` pad, black/`#18181b` graphite surface, `1px` border, no shadow
- other: `1px` inverted borders replace shadows on rows, accordions, and tiers

## SECTIONS
- header: full-bleed `#ebfb10` Announcement Bar (`~40px` h, centered `12px` w330 uppercase `+0.080em` black text + inline `'READ MORE ->'`); Nav on `#000000` canvas: left 4-dot cluster icon + lowercase `16px` w330 white wordmark; right 3 uppercase `13px` (`+0.040em`) links w/ `32px` gap + ghost btn + white filled nav btn + theme toggle
- hero: `#000000` canvas; left-aligned `50px` w330 white headline (`-0.025em`, lh `1.20`, max `600px`) + `15px` w400 `#9d9d9d` subtext (`+0.025em`) + `#ebfb10` filled CTA; right: monochromatic particle-scatter visualization (`~200` small white/`#bababa` dashes & dots in `~400x600px` vertical field, no photos)
- features: 3 cards on black/`#18181b` (`6px` radius, `30px` pad, `01-03` numbered annotation, uppercase label, body)
- how_it_works: 3 left-aligned numbered rows w/ hairline dividers, labels, descriptions, generous spacing
- testimonials: 2-3 quote cards on `#18181b` (`6px` radius, muted text, attribution)
- pricing: 3-tier cards w/ feature lists; 1 highlighted tier via `#ebfb10` accent border or filled CTA; no shadows
- faq: accordion rows w/ numbered prefix + uppercase label + expandable body + hairline dividers
- cta: full-bleed `#1019ec` plasma-blue section, white text/headline + `#ebfb10` filled button
- footer: `#000000` canvas, hairline above; muted `#9d9d9d` `13px` links (no underline, hover to `#ffffff`), secondary links, no icons

## DO / DONT
- do: w330 default (`400` only for `>2`-line body); positive tracking (`0.025-0.080em`) `<=16px` and negative (`-0.025` to `-0.050em`) `>=20px`; `#ebfb10` only for announcement bar + single primary CTA per view; `#1019ec` only as full-bleed section bg; `1px` inverted borders instead of shadows; `8px` spacing base; `0px` buttons/inputs/tags, `6px` cards only
- dont: no bold (`600+`) or semibold (`500+`); no shadows/glow; no extra chromatic colors beyond black/white/3 grays/lime/electric-blue; no blue/lime text on light bg; no centered body text (left-aligned throughout); no radius `>6px`; no uppercase tracking `<12px`

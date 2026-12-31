# THEME: Patch
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Bold Swiss-editorial/brutalist tech studio aesthetic; full-bleed electric indigo canvases alternating with crisp white/fog-gray grids, ultra-tight uppercase condensed display headlines, 1px structural borders, two-digit corner markers, and punchy orange inquiry CTAs
- brand: Fictional brand, product, and English copy; NEVER use "Patch", its logo, trademarks, or product names

## TOKENS
- light: `--color-pure-white: #ffffff` (`--bg-primary`, designated canvas override); `--color-fog-gray: #f2f2f2` (`--bg-secondary`); `--color-bone: #f8f8f8` (`--bg-tertiary`); `--color-mist: #ececec` (`--border-input`); `--color-gridline: #d3d3d3` (`--text-secondary`, `--border-muted`, 20% opacity hero gridlines, placeholder); `--color-ink: #212121` (`--text-primary`); `--color-electric-indigo: #1f00ff` (`--bg-canvas`, `--text-accent`, `--border-default`, headings/links); `--color-patch-orange: #ff622b` (`--accent-cta`, filled CTA buttons only, `#ffffff` text)
- dark: `.dark` and `@media (prefers-color-scheme: dark)` switch `--bg-primary`/`--bg-secondary`/`--text-primary`/`--border-*` seamlessly with light-on-dark contrast pairing; `localStorage` persistence + visible toggle
- shape: `--radius-sm: 5px`, `--radius-md: 5px`, `--radius-lg: 5px` (5px cap everywhere); `--shadow-sm: none`, `--shadow-md: none` (1px `#1f00ff` on light or 1px `#ffffff` on indigo carry weight); `--spacing-gap: 11px`, `--spacing-section: 80px`, `--spacing-card: 24px`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 100ms ease`, `--transition-normal: 150ms ease`, `--ease-standard: ease`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Bebas Neue', 'Anton', sans-serif` (Google Fonts substitute for PP Right; 800 weight, uppercase, 0.85-0.94 leading); `--font-body: 'Archivo', 'Inter', sans-serif` (300 secondary, 400 body, 600 uppercase labels/buttons; never 100-200)
- scale: hero display 90-133px (line-height 0.85, uppercase, centered); section/tier headers 24-29px (never display font below 21px); body/inputs 14px; buttons 13-14px uppercase Archivo 600
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: filled `#ff622b` orange (`--accent-cta`) with `#ffffff` Archivo 600 uppercase 13-14px text, 5px radius is the ONLY filled chromatic button; all others outlined or text; ghost `#ffffff` button on indigo canvas
- card: `#ffffff` bg, 1px `#1f00ff` border (or 1px `#d3d3d3` on pricing tiers), 5px radius, padding 24-38px, zero shadows
- other: input `#ffffff` bg, 1px `#ececec` border, 5px radius, padding 11px 14px, Archivo 400 14px `#212121`, `#d3d3d3` placeholder, 1px `#1f00ff` focus border; every section pairs with a two-digit square corner marker (`01`, `02`, `03`, etc.)

## SECTIONS
- header: indigo/white nav + theme toggle
- hero: full-bleed `#1f00ff` viewport with optional `#d3d3d3` 20% opacity gridline overlay; centered uppercase display 800 headline at 90-133px (0.85 leading, `#ffffff`); below headline: `#ffffff` card (5px radius, 1px `#1f00ff` border) holding centered black-line sketch illustration placeholder; ghost `#ffffff` CTA on canvas; top-right square corner marker `01`
- features: 3-column grid on `#f2f2f2` surface (1 col mobile); `#ffffff` illustration cards (1px `#1f00ff` border, 5px radius, 24-38px padding), centered sketch illustration placeholder, display 800 uppercase heading, left-aligned Archivo 400 body
- how_it_works: 3 steps; numbered section header (`01`, `02`, `03`) in display 800 ~29px `#1f00ff`; bordered square number marker, heading, left-aligned copy
- testimonials: bordered cards on `#f2f2f2` surface (5px radius, no shadow); Archivo 400 quote, Archivo 600 uppercase author
- pricing: 3-column grid on `#f2f2f2` surface; `#ffffff` cards (1px `#d3d3d3` border, 5px radius); tier name display 800 24-29px uppercase `#1f00ff`; commitment text Archivo 400 14px `#212121`; filled `#ff622b` INQUIRE button
- faq: 1px bordered accordion rows; Archivo 600 question, Archivo 400 answer (`aria-expanded`)
- cta: full-bleed `#1f00ff` indigo band with headline and filled `#ff622b` CTA
- footer: secondary links in Archivo 400/600; social proof icon cluster (small bordered squares with Material glyphs)

## DO / DONT
- do: use `#1f00ff` as dominant chromatic (backgrounds, borders, headings, links); use `#ffffff` as designated canvas (overrides `common.md`); reserve `#ff622b` exclusively for filled CTA buttons; use 1px `#1f00ff` (light) or `#ffffff` (indigo) borders and 5px radius; left-align all body copy; pair every section with a two-digit square corner marker
- dont: no filled blue buttons; no display font below 21px or on body copy; no drop shadows; no colors outside `#1f00ff`/`#ff622b`/white/grayscale; no radius >5px; no font weights 100-200; no centered body text (headlines may center)
